# Jotai State Management Rules

## Overview

This project uses **Jotai** as the primary state management solution. All business logic must live in Jotai atoms. This document outlines the rules, patterns, and best practices for state management in this codebase.

---

## Core Principle

**All business logic MUST live in Jotai atoms. Business logic MUST NOT live in regular classes.**

This ensures:
- ✅ Reactive, predictable state updates
- ✅ Easy testability and debugging
- ✅ Consistent patterns across the codebase
- ✅ Type-safe state management
- ✅ Minimal boilerplate
- ✅ Optimal React integration

---

## Installation

```bash
npm install jotai
```

---

## Rules & Guidelines

### Rule 1: Business Logic in Atoms Only

**DO:** Put business logic in Jotai atoms
```typescript
// ✅ CORRECT - Business logic in atoms
import { atom } from 'jotai';

// State atoms
export const cartItemsAtom = atom<CartItem[]>([]);
export const couponCodeAtom = atom<string>('');

// Derived atoms with logic
export const cartTotalsAtom = atom((get) => {
  const items = get(cartItemsAtom);
  const couponCode = get(couponCodeAtom);

  const subtotal = items.reduce((sum, item) => {
    const modsTotal = item.mods?.reduce((modSum, mod) => modSum + (mod.price || 0), 0) || 0;
    return sum + (item.price + modsTotal) * item.qty;
  }, 0);

  // Apply coupon discount logic
  let discountedSubtotal = subtotal;
  if (couponCode === 'WELCOME10') {
    discountedSubtotal = subtotal * 0.9;
  }

  const tax = Math.round(discountedSubtotal * 0.0875);
  const grandTotal = discountedSubtotal + tax;

  return {
    subtotal: discountedSubtotal,
    tax,
    grandTotal,
  };
});

// Write atoms for actions
export const addToCartAtom = atom(
  null,
  (get, set, item: Omit<CartItem, 'id'>) => {
    const currentItems = get(cartItemsAtom);
    const id = `line-${Date.now()}-${Math.random().toString(36).substr(2, 9)}`;
    set(cartItemsAtom, [...currentItems, { ...item, id }]);
  }
);
```

**DON'T:** Use classes for business logic
```typescript
// ❌ WRONG - Business logic in classes
class CartManager {
  private items: CartItem[] = [];

  addItem(item: CartItem) {
    this.items.push(item);
  }

  getTotals() {
    // Business logic here
  }
}
```

---

### Rule 2: Atom Organization Structure

Organize atoms by feature/domain in dedicated files:

```
/src/atoms
├── /cart
│   ├── cartAtoms.ts        # Cart state and derived atoms
│   ├── cartActions.ts      # Cart write atoms (actions)
│   └── types.ts            # TypeScript types
├── /auth
│   ├── authAtoms.ts
│   └── authActions.ts
├── /menu
│   ├── menuAtoms.ts
│   └── menuActions.ts
├── /loyalty
│   ├── loyaltyAtoms.ts
│   └── loyaltyActions.ts
└── index.ts                # Re-export all atoms
```

---

### Rule 3: Atom Types and Patterns

#### Primitive Atoms (State)
```typescript
import { atom } from 'jotai';

// Simple state atoms
export const userAtom = atom<User | null>(null);
export const isLoadingAtom = atom<boolean>(false);
export const errorAtom = atom<string | null>(null);
```

#### Derived Atoms (Read-only)
```typescript
// Computed state based on other atoms
export const isAuthenticatedAtom = atom((get) => {
  const user = get(userAtom);
  return user !== null;
});

export const cartItemCountAtom = atom((get) => {
  const items = get(cartItemsAtom);
  return items.reduce((sum, item) => sum + item.qty, 0);
});
```

#### Write Atoms (Actions)
```typescript
// Actions that modify state
export const loginAtom = atom(
  null,
  async (get, set, credentials: { email: string; password: string }) => {
    set(isLoadingAtom, true);
    set(errorAtom, null);

    try {
      const user = await authService.login(credentials);
      set(userAtom, user);
    } catch (error) {
      set(errorAtom, error.message);
    } finally {
      set(isLoadingAtom, false);
    }
  }
);
```

#### Read-Write Atoms
```typescript
// Atoms that can both read and write
export const searchQueryAtom = atom(
  '', // initial value
  (get, set, newValue: string) => {
    // You can add side effects or validation here
    const trimmed = newValue.trim();
    set(searchQueryAtom, trimmed);
  }
);
```

---

### Rule 4: Async Logic in Atoms

**DO:** Handle async operations in write atoms
```typescript
import { atom } from 'jotai';

export const fetchMenuAtom = atom(
  null,
  async (get, set) => {
    set(menuLoadingAtom, true);
    set(menuErrorAtom, null);

    try {
      const menu = await menuService.fetchMenu();
      set(menuItemsAtom, menu);
    } catch (error) {
      set(menuErrorAtom, error.message);
    } finally {
      set(menuLoadingAtom, false);
    }
  }
);
```

**DO:** Use atomWithStorage for persistence
```typescript
import { atomWithStorage } from 'jotai/utils';

// Automatically syncs with localStorage
export const cartItemsAtom = atomWithStorage<CartItem[]>(
  'tabsy-cart',
  []
);
```

---

### Rule 5: Component Integration

**DO:** Use atoms in components with hooks
```typescript
import { useAtom, useAtomValue, useSetAtom } from 'jotai';
import { cartItemsAtom, addToCartAtom, cartTotalsAtom } from '@/atoms/cart';

function CartComponent() {
  // Read and write
  const [items, setItems] = useAtom(cartItemsAtom);

  // Read-only (more performant)
  const totals = useAtomValue(cartTotalsAtom);

  // Write-only (for actions)
  const addToCart = useSetAtom(addToCartAtom);

  return (
    <div>
      <p>Items: {items.length}</p>
      <p>Total: ${totals.grandTotal / 100}</p>
      <button onClick={() => addToCart(newItem)}>Add Item</button>
    </div>
  );
}
```

**DON'T:** Mix local state with business logic
```typescript
// ❌ WRONG - Business logic in component state
function CartComponent() {
  const [items, setItems] = useState<CartItem[]>([]);

  const calculateTotal = () => {
    // Complex business logic here - should be in atom!
    return items.reduce((sum, item) => sum + item.price, 0);
  };
}
```

---

### Rule 6: Testing Atoms

Atoms are easy to test in isolation:

```typescript
import { createStore } from 'jotai';
import { cartItemsAtom, addToCartAtom, cartTotalsAtom } from './cartAtoms';

describe('Cart Atoms', () => {
  it('should calculate totals correctly', () => {
    const store = createStore();

    // Set initial state
    store.set(cartItemsAtom, [
      { id: '1', name: 'Item 1', price: 1000, qty: 2 },
      { id: '2', name: 'Item 2', price: 500, qty: 1 },
    ]);

    // Get computed value
    const totals = store.get(cartTotalsAtom);

    expect(totals.subtotal).toBe(2500);
  });

  it('should add item to cart', () => {
    const store = createStore();

    const newItem = { name: 'New Item', price: 1000, qty: 1 };
    store.set(addToCartAtom, newItem);

    const items = store.get(cartItemsAtom);
    expect(items).toHaveLength(1);
    expect(items[0].name).toBe('New Item');
  });
});
```

---

### Rule 7: Atom Families for Dynamic Data

Use `atomFamily` for dynamic collections:

```typescript
import { atomFamily } from 'jotai/utils';

// Create atoms dynamically based on ID
export const menuItemAtomFamily = atomFamily((itemId: string) =>
  atom<MenuItem | null>(null)
);

// Usage in component
function MenuItemDetail({ itemId }: { itemId: string }) {
  const item = useAtomValue(menuItemAtomFamily(itemId));
  return <div>{item?.name}</div>;
}
```

---

### Rule 8: Debugging Atoms

Use Jotai DevTools for debugging:

```typescript
// In development, wrap your app with DevTools
import { DevTools } from 'jotai-devtools';
import 'jotai-devtools/styles.css';

function App() {
  return (
    <>
      {process.env.NODE_ENV === 'development' && <DevTools />}
      <YourApp />
    </>
  );
}
```

Enable debugging for specific atoms:

```typescript
import { atom } from 'jotai';

export const debugCartAtom = atom((get) => {
  const items = get(cartItemsAtom);
  console.log('Cart items changed:', items);
  return items;
});
```

---

## Migration Guide

### Converting Existing Code to Jotai

#### Before (Context API):
```typescript
// ❌ OLD - Context + useState
const CartContext = createContext<CartContextType | undefined>(undefined);

export function CartProvider({ children }: { children: ReactNode }) {
  const [items, setItems] = useState<CartItem[]>([]);
  const [totals, setTotals] = useState<CartTotals>({...});

  const addItem = (item: CartItem) => {
    setItems([...items, item]);
  };

  return (
    <CartContext.Provider value={{ items, totals, addItem }}>
      {children}
    </CartContext.Provider>
  );
}
```

#### After (Jotai):
```typescript
// ✅ NEW - Jotai atoms
import { atom } from 'jotai';

export const cartItemsAtom = atom<CartItem[]>([]);

export const cartTotalsAtom = atom((get) => {
  const items = get(cartItemsAtom);
  // Calculate totals
  return {...};
});

export const addItemAtom = atom(
  null,
  (get, set, item: CartItem) => {
    const currentItems = get(cartItemsAtom);
    set(cartItemsAtom, [...currentItems, item]);
  }
);

// In component
function Cart() {
  const items = useAtomValue(cartItemsAtom);
  const totals = useAtomValue(cartTotalsAtom);
  const addItem = useSetAtom(addItemAtom);

  return <div>...</div>;
}
```

---

## Best Practices

### ✅ DO:
1. **Keep atoms focused** - One responsibility per atom
2. **Use descriptive names** - `cartItemsAtom`, not `itemsAtom`
3. **Leverage derived atoms** - Compute values instead of storing them
4. **Use atomWithStorage** - For persistent state
5. **Type everything** - Full TypeScript support
6. **Colocate related atoms** - Group by feature/domain
7. **Use write atoms for actions** - Clear separation of concerns
8. **Test atoms in isolation** - Easy unit testing

### ❌ DON'T:
1. **Don't use classes for business logic** - Use atoms instead
2. **Don't mix useState with business logic** - Use atoms
3. **Don't store derived state** - Use derived atoms
4. **Don't mutate atom values** - Always return new objects/arrays
5. **Don't put UI state in atoms** - Local component state is fine for UI-only state (modals, hover states, etc.)
6. **Don't create global atoms unnecessarily** - Use local atoms when appropriate

---

## Examples by Feature

### Cart Management
```typescript
// /src/atoms/cart/cartAtoms.ts
import { atom } from 'jotai';
import { atomWithStorage } from 'jotai/utils';

export const cartItemsAtom = atomWithStorage<CartItem[]>('cart', []);
export const couponCodeAtom = atom<string>('');
export const tipPercentageAtom = atom<number>(0);

export const cartSubtotalAtom = atom((get) => {
  const items = get(cartItemsAtom);
  return items.reduce((sum, item) => sum + item.price * item.qty, 0);
});

export const cartTotalAtom = atom((get) => {
  const subtotal = get(cartSubtotalAtom);
  const tipPercentage = get(tipPercentageAtom);
  const tip = Math.round(subtotal * (tipPercentage / 100));
  const tax = Math.round(subtotal * 0.0875);

  return subtotal + tip + tax;
});
```

### Authentication
```typescript
// /src/atoms/auth/authAtoms.ts
import { atom } from 'jotai';
import { atomWithStorage } from 'jotai/utils';

export const userAtom = atomWithStorage<User | null>('user', null);
export const authLoadingAtom = atom<boolean>(false);
export const authErrorAtom = atom<string | null>(null);

export const isAuthenticatedAtom = atom((get) => {
  return get(userAtom) !== null;
});

export const loginAtom = atom(
  null,
  async (get, set, credentials: Credentials) => {
    set(authLoadingAtom, true);
    set(authErrorAtom, null);

    try {
      const user = await authService.login(credentials);
      set(userAtom, user);
    } catch (error) {
      set(authErrorAtom, error.message);
    } finally {
      set(authLoadingAtom, false);
    }
  }
);

export const logoutAtom = atom(null, (get, set) => {
  set(userAtom, null);
  set(cartItemsAtom, []);
  // Clear other user-specific state
});
```

### Menu/Products
```typescript
// /src/atoms/menu/menuAtoms.ts
import { atom } from 'jotai';

export const menuItemsAtom = atom<MenuItem[]>([]);
export const menuLoadingAtom = atom<boolean>(false);
export const searchQueryAtom = atom<string>('');
export const selectedCategoryAtom = atom<string | null>(null);

export const filteredMenuItemsAtom = atom((get) => {
  const items = get(menuItemsAtom);
  const query = get(searchQueryAtom).toLowerCase();
  const category = get(selectedCategoryAtom);

  return items.filter((item) => {
    const matchesSearch = item.name.toLowerCase().includes(query);
    const matchesCategory = !category || item.category === category;
    return matchesSearch && matchesCategory;
  });
});

export const fetchMenuAtom = atom(
  null,
  async (get, set) => {
    set(menuLoadingAtom, true);
    try {
      const items = await menuService.fetchMenu();
      set(menuItemsAtom, items);
    } finally {
      set(menuLoadingAtom, false);
    }
  }
);
```

---

## Additional Resources

- [Jotai Documentation](https://jotai.org)
- [Jotai Best Practices](https://jotai.org/docs/basics/primitives)
- [Jotai DevTools](https://jotai.org/docs/tools/devtools)
- [Testing with Jotai](https://jotai.org/docs/guides/testing)

---

## Summary

- ✅ All business logic lives in Jotai atoms
- ✅ No business logic in classes or components
- ✅ Atoms are organized by feature/domain
- ✅ Use primitive, derived, and write atoms appropriately
- ✅ Leverage TypeScript for type safety
- ✅ Test atoms in isolation
- ✅ Use atomWithStorage for persistence

By following these rules, we maintain a clean, predictable, and scalable state management architecture throughout the application.
