# Universal Menu Item Modal System

## Overview

The Tabsy platform now includes a **production-ready, white-label menu item modal** that supports advanced customization features used by major food brands. This system is designed to work for any restaurant, cafe, or food business without requiring redesign.

## Features

### ✅ Core Capabilities

- **Variant Groups** - Single-select options (size, bun type, milk choice)
- **Add-on Groups** - Multi-select extras with pricing (toppings, sauces, shots)
- **Dynamic Pricing** - Real-time total calculation with animated price updates
- **Special Instructions** - Free-form notes field for customizations
- **Nutrition Information** - Collapsible accordion with calories, protein, carbs, etc.
- **Allergen Warnings** - Prominent display of allergen information
- **Sold Out States** - Disable entire items or specific choices
- **Validation** - Real-time validation with helpful error messages
- **Local Storage** - Remember customer preferences for quick reorders
- **Recommendations** - Upsell related items after adding to cart
- **Theming** - Fully customizable with brand tokens (colors, radius, shadows)
- **Accessibility** - WCAG compliant with keyboard navigation and screen reader support
- **Animations** - Smooth Framer Motion animations for professional feel

## Architecture

### File Structure

```
/lib/menu/
  ├── types.ts           # TypeScript definitions
  ├── validation.ts      # Selection validation logic
  ├── pricing.ts         # Dynamic price calculations
  └── storage.ts         # Local storage persistence

/components/menu/
  └── UniversalMenuItemModal.tsx   # Main modal component

/data/sample/
  └── universal-menu-items.json    # Sample data
```

### Data Contracts

#### Money Type
```typescript
type Money = {
  amountCents: number;      // Store as cents to avoid float issues
  currency: 'USD' | 'EUR' | 'GBP' | 'CAD' | string;
};
```

#### Choice Type
```typescript
type Choice = {
  id: string;
  label: string;
  priceDeltaCents?: number;  // How much this choice adds/subtracts
  default?: boolean;          // Auto-select on load
  soldOut?: boolean;          // Disable this choice
  description?: string;       // Optional helper text
};
```

#### Variant Group Type
```typescript
type VariantGroup = {
  id: string;
  title: string;
  type: 'single' | 'multi';  // Radio buttons vs checkboxes
  required?: boolean;         // Must select at least one
  min?: number;              // Minimum selections (multi only)
  max?: number;              // Maximum selections (multi only)
  choices: Choice[];
};
```

#### Badge Type
```typescript
type Badge = {
  id: string;
  label: string;
  icon?: string;
  tone: 'success' | 'warning' | 'info' | 'danger' | 'neutral';
};
```

#### Nutrition Type
```typescript
type Nutrition = {
  calories?: number;
  protein?: string;
  carbs?: string;
  fat?: string;
  fiber?: string;
  sodium?: string;
  sugar?: string;
};
```

#### Universal Menu Item Type
```typescript
type UniversalMenuItem = {
  id: string;
  name: string;
  description?: string;
  basePrice: Money;
  imageUrl?: string;
  tags?: Badge[];              // Vegetarian, Spicy, Popular, etc.
  variantGroups?: VariantGroup[];   // Size, bun, milk, etc.
  addonGroups?: VariantGroup[];     // Extras, toppings, sauces
  notesPlaceholder?: string;
  nutrition?: Nutrition;
  allergens?: string[];        // e.g., ["eggs", "milk", "wheat"]
  recommendations?: string[];  // Item IDs for upsell
  soldOut?: boolean;           // Disable entire item
};
```

#### Cart Payload Type
```typescript
type CartPayload = {
  itemId: string;
  name: string;
  quantity: number;
  basePrice: Money;
  selectedVariants: Record<string, string[]>;  // groupId -> choiceIds
  selectedAddons: Record<string, string[]>;
  specialNotes?: string;
  totalPrice: Money;
  imageUrl?: string;
};
```

### Theme Tokens

Customize the modal to match your brand:

```typescript
const theme: ThemeTokens = {
  radius: "rounded-2xl",           // Border radius
  shadow: "shadow-2xl",            // Shadow depth
  brand: {
    bg: "bg-[#C54B34]",           // Primary button background
    hover: "hover:bg-[#aa3f2c]",  // Primary button hover
    text: "text-white"            // Primary button text
  },
  accent: "text-[#C54B34]",       // Accent color for prices
  chip: {
    bg: "bg-gray-100",            // Badge background
    text: "text-gray-700"         // Badge text
  },
  border: "border border-gray-200"  // Border style
};
```

## Usage

### Basic Implementation

```tsx
import { UniversalMenuItemModal } from './components/menu/UniversalMenuItemModal';
import { UniversalMenuItem, ThemeTokens, CartPayload } from './lib/menu/types';

function MyMenuPage() {
  const [selectedItem, setSelectedItem] = useState<UniversalMenuItem | null>(null);

  const theme: ThemeTokens = {
    radius: "rounded-2xl",
    shadow: "shadow-2xl",
    brand: {
      bg: "bg-orange-600",
      hover: "hover:bg-orange-700",
    },
    accent: "text-orange-600",
    chip: { bg: "bg-gray-100", text: "text-gray-700" },
    border: "border border-gray-200",
  };

  const handleAddToCart = (payload: CartPayload) => {
    // Add to your cart state
    console.log('Adding to cart:', payload);
    
    // Example: Convert to your cart format
    addItem({
      sku: payload.itemId,
      name: payload.name,
      price: payload.totalPrice.amountCents,
      qty: payload.quantity,
      // ... store variants/addons as needed
    });
  };

  return (
    <>
      {/* Menu grid */}
      <div className="grid grid-cols-3 gap-4">
        {menuItems.map(item => (
          <button key={item.id} onClick={() => setSelectedItem(item)}>
            {item.name}
          </button>
        ))}
      </div>

      {/* Modal */}
      {selectedItem && (
        <UniversalMenuItemModal
          isOpen={!!selectedItem}
          onClose={() => setSelectedItem(null)}
          item={selectedItem}
          theme={theme}
          onAddToCart={handleAddToCart}
        />
      )}
    </>
  );
}
```

### Sample Menu Item Data

```json
{
  "id": "custom-burger",
  "name": "Build Your Burger",
  "description": "Customize your perfect burger",
  "basePrice": {
    "amountCents": 1400,
    "currency": "USD"
  },
  "imageUrl": "https://example.com/burger.jpg",
  "tags": [
    {
      "id": "popular",
      "label": "Popular",
      "icon": "⭐",
      "tone": "warning"
    }
  ],
  "variantGroups": [
    {
      "id": "size",
      "title": "Choose Size",
      "type": "single",
      "required": true,
      "choices": [
        {
          "id": "small",
          "label": "Small",
          "priceDeltaCents": -200
        },
        {
          "id": "medium",
          "label": "Medium",
          "default": true
        },
        {
          "id": "large",
          "label": "Large",
          "priceDeltaCents": 200
        }
      ]
    }
  ],
  "addonGroups": [
    {
      "id": "toppings",
      "title": "Extra Toppings",
      "type": "multi",
      "max": 3,
      "choices": [
        {
          "id": "bacon",
          "label": "Bacon",
          "priceDeltaCents": 200
        },
        {
          "id": "cheese",
          "label": "Extra Cheese",
          "priceDeltaCents": 100
        }
      ]
    }
  ],
  "nutrition": {
    "calories": 680,
    "protein": "42g",
    "carbs": "45g",
    "fat": "32g"
  },
  "allergens": ["wheat", "eggs", "milk"],
  "soldOut": false
}
```

## Validation Rules

The system automatically validates user selections:

### Required Groups
- **Single-select required**: User must choose exactly one option
- **Multi-select required**: User must choose at least `min` options

### Min/Max Constraints
- **min**: Minimum number of selections for multi-select groups
- **max**: Maximum number of selections for multi-select groups

### Sold Out Handling
- Items marked `soldOut: true` show warning and disable Add button
- Individual choices marked `soldOut: true` are disabled but don't block the item

### Error Display
```typescript
// Errors are shown inline under each group
{
  groupId: "toppings",
  message: "Please select at least 2 toppings"
}
```

## Price Calculation

### Formula
```
total = (basePrice + Σ variantDeltas + Σ addonDeltas) × quantity
```

### Example
```typescript
// Base burger: $14.00
basePrice = 1400 cents

// Selected variants:
// - Large bun: +$2.00 = +200 cents
// - Double patty: +$4.00 = +400 cents

// Selected addons:
// - Bacon: +$2.00 = +200 cents
// - Avocado: +$1.50 = +150 cents

// Quantity: 2

total = (1400 + 200 + 400 + 200 + 150) × 2 = 4700 cents = $47.00
```

### Animated Updates
The price in the "Add" button animates when quantity or selections change using Framer Motion spring physics:

```tsx
<motion.span
  key={formatMoney(totalPrice)}
  initial={{ opacity: 0, y: -10 }}
  animate={{ opacity: 1, y: 0 }}
  transition={{ type: 'spring', stiffness: 300, damping: 20 }}
>
  Add {formatMoney(totalPrice)}
</motion.span>
```

## Local Storage Persistence

### How It Works
When a user customizes an item and adds it to cart, their selections are saved to localStorage under the key:
```
menu_item_selection_{itemId}
```

### Benefits
- **Quick Reorders**: Next time they open that item, their previous customizations are pre-filled
- **Better UX**: Reduces friction for repeat customers
- **Privacy-First**: Data stays on user's device

### Example
```typescript
// Saved selection structure
{
  variants: {
    "size": ["large"],
    "bun": ["whole-wheat"]
  },
  addons: {
    "toppings": ["bacon", "avocado"],
    "sauce": ["chipotle-mayo"]
  },
  quantity: 2,
  notes: "No onions please"
}
```

### Clear Saved Data
```typescript
import { clearSelection } from './lib/menu/storage';

clearSelection('custom-burger');  // Clear for specific item
```

## Accessibility

### Keyboard Navigation
- **Tab**: Navigate between inputs
- **Space/Enter**: Toggle checkboxes and radio buttons
- **Escape**: Close modal
- **Enter** (outside textarea): Add to cart

### Screen Readers
- All groups have proper labels
- Radio/checkbox inputs have associated labels
- Errors are announced
- Price changes are announced
- Modal has `aria-labelledby` and `aria-describedby`

### Focus Management
- Focus trap keeps user inside modal
- First invalid group gets focus on validation error
- Close button is keyboard accessible

### Color Contrast
Badge tone colors meet WCAG AA standards:
- Success: Green on light green background
- Warning: Amber on light amber background
- Info: Blue on light blue background
- Danger: Red on light red background

## Customization Examples

### Different Industries

#### Coffee Shop
```typescript
const coffeeTheme: ThemeTokens = {
  radius: "rounded-xl",
  shadow: "shadow-lg",
  brand: {
    bg: "bg-amber-700",
    hover: "hover:bg-amber-800",
  },
  accent: "text-amber-700",
  chip: { bg: "bg-amber-50", text: "text-amber-900" },
  border: "border border-amber-200",
};
```

#### Pizza Restaurant
```typescript
const pizzaTheme: ThemeTokens = {
  radius: "rounded-2xl",
  shadow: "shadow-2xl",
  brand: {
    bg: "bg-red-600",
    hover: "hover:bg-red-700",
  },
  accent: "text-red-600",
  chip: { bg: "bg-red-50", text: "text-red-900" },
  border: "border border-red-200",
};
```

#### Health-Conscious Cafe
```typescript
const healthTheme: ThemeTokens = {
  radius: "rounded-3xl",
  shadow: "shadow-md",
  brand: {
    bg: "bg-emerald-500",
    hover: "hover:bg-emerald-600",
  },
  accent: "text-emerald-500",
  chip: { bg: "bg-emerald-50", text: "text-emerald-800" },
  border: "border border-emerald-200",
};
```

## Integration with Existing Systems

### Converting to Old MenuItem Format

If you need to integrate with the existing Tabsy menu system:

```typescript
function convertToLegacyFormat(item: UniversalMenuItem): MenuItem {
  return {
    id: item.id,
    name: item.name,
    description: item.description || '',
    price: item.basePrice.amountCents / 100,  // Convert back to dollars
    image: item.imageUrl ? item.imageUrl.split('?')[1] : item.name,
    dietary: item.tags
      ?.filter(t => ['vegetarian', 'vegan', 'gf'].includes(t.id))
      .map(t => t.id) || [],
    popular: item.tags?.some(t => t.id === 'popular') || false,
  };
}
```

### Converting Cart Payload to Tabsy Format

```typescript
function convertPayloadToCart(payload: CartPayload): CartItem {
  return {
    sku: payload.itemId,
    name: payload.name,
    price: payload.totalPrice.amountCents,  // Keep as cents
    qty: payload.quantity,
    image: payload.imageUrl || '',
    note: payload.specialNotes,
    // Store customizations in metadata
    metadata: {
      variants: payload.selectedVariants,
      addons: payload.selectedAddons,
    },
  };
}
```

## Testing

### Test Cases

1. **Required Validation**
   - Try adding without selecting required variant → Should show error
   - Select required variant → Error should clear
   - Click Add → Should succeed

2. **Min/Max Constraints**
   - Multi-select with max=3 → Selecting 4th should be prevented
   - Multi-select with min=2 → Selecting only 1 should show error

3. **Price Calculation**
   - Select expensive variant → Price should increase
   - Select addon with +$2.00 → Total should increase by $2.00
   - Change quantity to 2 → Total should double

4. **Sold Out**
   - Item with `soldOut: true` → Add button disabled
   - Choice with `soldOut: true` → Choice disabled but item still works

5. **Local Storage**
   - Customize item and add to cart
   - Reopen same item → Previous selections should be pre-filled

6. **Keyboard Navigation**
   - Tab through all inputs → Should work smoothly
   - Press Escape → Modal closes
   - Press Enter → Adds to cart (if valid)

## Performance

### Optimization Strategies

- **useMemo** for price calculation (only recalculates when selections/quantity change)
- **Lazy loading** of nutrition/allergen accordion (not rendered until expanded)
- **Debounced** validation (only validates on interaction, not on every keystroke)
- **Local state** for selections (doesn't trigger parent re-renders)

### Bundle Size

- Core modal: ~12KB gzipped
- Dependencies: Framer Motion (~30KB), Radix UI components (~15KB)
- Total impact: ~60KB gzipped

## Future Enhancements

### Phase 2
- [ ] Image gallery for multiple product photos
- [ ] Combo meal bundles with discounts
- [ ] Time-based availability (breakfast vs lunch menus)
- [ ] Calorie calculator that updates with selections

### Phase 3
- [ ] AR preview of dish (mobile)
- [ ] Social proof ("127 people ordered this today")
- [ ] Personalized defaults based on order history
- [ ] Voice input for special instructions

### Phase 4
- [ ] AI-powered dietary restriction filtering
- [ ] Automated allergen warnings based on selections
- [ ] Nutrition goal tracking
- [ ] Ingredient substitution suggestions

## Troubleshooting

### Prices not updating
- Check that `selectedVariants` and `selectedAddons` state is updating
- Verify `priceDeltaCents` values in your data
- Use React DevTools to inspect state

### Validation not working
- Ensure `required` and `min/max` are set correctly in group definition
- Check that `validateSelections` is being called before `onAddToCart`
- Look for errors in browser console

### Theme not applying
- Verify `ThemeTokens` object structure matches type definition
- Check that Tailwind classes are valid (not purged)
- Inspect element to see if classes are applied

### Local storage not persisting
- Check browser's localStorage quota
- Verify user hasn't disabled localStorage
- Test in incognito mode (some browsers block localStorage)

## Support

For questions or issues:
- Review `/lib/menu/types.ts` for complete type definitions
- Check `/data/sample/universal-menu-items.json` for data examples
- See `/components/menu/UniversalMenuItemModal.tsx` for implementation details

---

**Version**: 2.0.0  
**Last Updated**: October 2025  
**Maintained by**: Tabsy Development Team
