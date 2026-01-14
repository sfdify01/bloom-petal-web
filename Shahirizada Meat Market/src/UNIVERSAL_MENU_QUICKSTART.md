# Universal Menu Modal - Quick Start Guide

## 🚀 Get Started in 5 Minutes

### Option 1: Use with New Menu Data (Recommended)

If you're creating a new menu system with variants and add-ons:

```tsx
import { useState } from 'react';
import { UniversalMenuItemModal } from './components/menu/UniversalMenuItemModal';
import { UniversalMenuItem, ThemeTokens } from './lib/menu/types';

// 1. Define your menu item with variants
const burgerItem: UniversalMenuItem = {
  id: 'custom-burger',
  name: 'Build Your Burger',
  description: 'Premium Angus beef with your choice of toppings',
  basePrice: { amountCents: 1400, currency: 'USD' },
  imageUrl: 'https://source.unsplash.com/800x600/?burger',
  tags: [
    { id: 'popular', label: 'Popular', icon: '⭐', tone: 'warning' }
  ],
  variantGroups: [
    {
      id: 'size',
      title: 'Choose Size',
      type: 'single',
      required: true,
      choices: [
        { id: 'small', label: 'Small', priceDeltaCents: -200 },
        { id: 'medium', label: 'Medium', default: true },
        { id: 'large', label: 'Large', priceDeltaCents: 200 }
      ]
    }
  ],
  addonGroups: [
    {
      id: 'toppings',
      title: 'Extra Toppings',
      type: 'multi',
      max: 3,
      choices: [
        { id: 'bacon', label: 'Bacon', priceDeltaCents: 200 },
        { id: 'cheese', label: 'Extra Cheese', priceDeltaCents: 100 }
      ]
    }
  ],
  nutrition: {
    calories: 680,
    protein: '42g',
    carbs: '45g',
    fat: '32g'
  },
  allergens: ['wheat', 'eggs', 'milk']
};

// 2. Define your brand theme
const theme: ThemeTokens = {
  radius: 'rounded-2xl',
  shadow: 'shadow-2xl',
  brand: {
    bg: 'bg-orange-600',
    hover: 'hover:bg-orange-700'
  },
  accent: 'text-orange-600',
  chip: { bg: 'bg-gray-100', text: 'text-gray-700' },
  border: 'border border-gray-200'
};

// 3. Use in your component
function MyMenu() {
  const [selectedItem, setSelectedItem] = useState<UniversalMenuItem | null>(null);

  const handleAddToCart = (payload) => {
    console.log('Add to cart:', payload);
    // Your cart logic here
  };

  return (
    <>
      <button onClick={() => setSelectedItem(burgerItem)}>
        Order Burger
      </button>

      {selectedItem && (
        <UniversalMenuItemModal
          isOpen={true}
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

### Option 2: Use with Existing Tabsy Menu Data

If you want to keep your current menu format but use the new modal:

```tsx
import { MenuModalAdapter } from './components/menu/MenuModalAdapter';
import { MenuItem } from './hooks/useConfig';

function MyMenu() {
  const [selectedItem, setSelectedItem] = useState<MenuItem | null>(null);

  // Your existing MenuItem format
  const menuItem: MenuItem = {
    id: 'avocado-toast',
    name: 'Avocado Toast',
    description: 'Sourdough, smashed avocado, cherry tomatoes',
    price: 14.00,
    image: 'breakfast avocado',
    dietary: ['vegetarian'],
    popular: true
  };

  return (
    <>
      <button onClick={() => setSelectedItem(menuItem)}>
        Order Item
      </button>

      {selectedItem && (
        <MenuModalAdapter
          item={selectedItem}
          brandColor="#E4572E"
          onClose={() => setSelectedItem(null)}
        />
      )}
    </>
  );
}
```

## 📋 Common Patterns

### Coffee Shop with Sizes and Milk Options

```json
{
  "id": "latte",
  "name": "Latte",
  "basePrice": { "amountCents": 450, "currency": "USD" },
  "variantGroups": [
    {
      "id": "size",
      "title": "Size",
      "type": "single",
      "required": true,
      "choices": [
        { "id": "tall", "label": "Tall (12oz)", "priceDeltaCents": -50 },
        { "id": "grande", "label": "Grande (16oz)", "default": true },
        { "id": "venti", "label": "Venti (20oz)", "priceDeltaCents": 75 }
      ]
    },
    {
      "id": "milk",
      "title": "Milk Choice",
      "type": "single",
      "required": true,
      "choices": [
        { "id": "whole", "label": "Whole Milk", "default": true },
        { "id": "oat", "label": "Oat Milk", "priceDeltaCents": 75 },
        { "id": "almond", "label": "Almond Milk", "priceDeltaCents": 75 }
      ]
    }
  ],
  "addonGroups": [
    {
      "id": "shots",
      "title": "Extra Shots",
      "type": "multi",
      "max": 3,
      "choices": [
        { "id": "espresso", "label": "Espresso Shot", "priceDeltaCents": 75 }
      ]
    }
  ]
}
```

### Pizza with Crust, Size, and Toppings

```json
{
  "id": "custom-pizza",
  "name": "Build Your Pizza",
  "basePrice": { "amountCents": 1200, "currency": "USD" },
  "variantGroups": [
    {
      "id": "size",
      "title": "Size",
      "type": "single",
      "required": true,
      "choices": [
        { "id": "small", "label": "Small (10\")", "priceDeltaCents": -300 },
        { "id": "medium", "label": "Medium (12\")", "default": true },
        { "id": "large", "label": "Large (14\")", "priceDeltaCents": 300 },
        { "id": "xlarge", "label": "X-Large (16\")", "priceDeltaCents": 500 }
      ]
    },
    {
      "id": "crust",
      "title": "Crust",
      "type": "single",
      "required": true,
      "choices": [
        { "id": "regular", "label": "Regular", "default": true },
        { "id": "thin", "label": "Thin & Crispy" },
        { "id": "thick", "label": "Thick Crust", "priceDeltaCents": 200 },
        { "id": "stuffed", "label": "Stuffed Crust", "priceDeltaCents": 300 }
      ]
    }
  ],
  "addonGroups": [
    {
      "id": "toppings",
      "title": "Toppings",
      "type": "multi",
      "min": 1,
      "max": 5,
      "choices": [
        { "id": "pepperoni", "label": "Pepperoni", "priceDeltaCents": 150 },
        { "id": "mushrooms", "label": "Mushrooms", "priceDeltaCents": 100 },
        { "id": "olives", "label": "Black Olives", "priceDeltaCents": 100 },
        { "id": "sausage", "label": "Italian Sausage", "priceDeltaCents": 150 }
      ]
    }
  ]
}
```

### Salad with Protein and Dressing

```json
{
  "id": "custom-salad",
  "name": "Build Your Salad",
  "basePrice": { "amountCents": 900, "currency": "USD" },
  "variantGroups": [
    {
      "id": "base",
      "title": "Base",
      "type": "single",
      "required": true,
      "choices": [
        { "id": "romaine", "label": "Romaine", "default": true },
        { "id": "spinach", "label": "Baby Spinach" },
        { "id": "mixed", "label": "Mixed Greens" },
        { "id": "kale", "label": "Kale", "priceDeltaCents": 100 }
      ]
    },
    {
      "id": "protein",
      "title": "Add Protein",
      "type": "single",
      "required": false,
      "choices": [
        { "id": "none", "label": "No Protein", "default": true },
        { "id": "falafel", "label": "Falafel", "priceDeltaCents": 300 },
        { "id": "salmon", "label": "Grilled Salmon", "priceDeltaCents": 600 },
        { "id": "tofu", "label": "Crispy Tofu", "priceDeltaCents": 300 }
      ]
    },
    {
      "id": "dressing",
      "title": "Dressing",
      "type": "single",
      "required": true,
      "choices": [
        { "id": "ranch", "label": "Ranch", "default": true },
        { "id": "caesar", "label": "Caesar" },
        { "id": "vinaigrette", "label": "Balsamic Vinaigrette" },
        { "id": "none", "label": "No Dressing" }
      ]
    }
  ]
}
```

## 🎨 Theming Examples

### Modern Tech Startup
```typescript
const theme: ThemeTokens = {
  radius: 'rounded-3xl',
  shadow: 'shadow-xl',
  brand: {
    bg: 'bg-indigo-600',
    hover: 'hover:bg-indigo-700'
  },
  accent: 'text-indigo-600',
  chip: { bg: 'bg-indigo-50', text: 'text-indigo-900' },
  border: 'border border-indigo-200'
};
```

### Classic Italian Restaurant
```typescript
const theme: ThemeTokens = {
  radius: 'rounded-xl',
  shadow: 'shadow-2xl',
  brand: {
    bg: 'bg-red-700',
    hover: 'hover:bg-red-800'
  },
  accent: 'text-red-700',
  chip: { bg: 'bg-red-50', text: 'text-red-900' },
  border: 'border border-red-200'
};
```

### Health & Wellness Cafe
```typescript
const theme: ThemeTokens = {
  radius: 'rounded-2xl',
  shadow: 'shadow-lg',
  brand: {
    bg: 'bg-emerald-500',
    hover: 'hover:bg-emerald-600'
  },
  accent: 'text-emerald-500',
  chip: { bg: 'bg-emerald-50', text: 'text-emerald-800' },
  border: 'border border-emerald-200'
};
```

## 🔧 Helper Functions

### Format Money
```typescript
import { formatMoney, toMoney } from './lib/menu/types';

const price = toMoney(1450, 'USD');
console.log(formatMoney(price));  // "$14.50"
```

### Calculate Price
```typescript
import { calculateTotalPrice } from './lib/menu/pricing';

const total = calculateTotalPrice(
  item,
  { size: ['large'], crust: ['stuffed'] },  // variants
  { toppings: ['pepperoni', 'mushrooms'] },  // addons
  2  // quantity
);
console.log(formatMoney(total));  // "$42.00"
```

### Validate Selections
```typescript
import { validateSelections } from './lib/menu/validation';

const errors = validateSelections(
  item.variantGroups,
  selectedVariants
);

if (errors.length > 0) {
  console.error('Validation errors:', errors);
}
```

## 🐛 Common Issues

### Issue: Prices showing as "$0.00"
**Solution**: Ensure `basePrice.amountCents` is set correctly (multiply dollars by 100)

```typescript
// ❌ Wrong
basePrice: { amountCents: 14.00, currency: 'USD' }

// ✅ Correct
basePrice: { amountCents: 1400, currency: 'USD' }  // $14.00
```

### Issue: Theme colors not applying
**Solution**: Use Tailwind's JIT syntax with bracket notation

```typescript
// ❌ Wrong (won't work with dynamic values)
bg: `bg-${brandColor}`

// ✅ Correct
bg: `bg-[${brandColor}]`
// or better, use predefined Tailwind classes
bg: 'bg-orange-600'
```

### Issue: Validation always fails
**Solution**: Check that `required` groups have selections

```typescript
// For required single-select, must have exactly 1 choice
selectedVariants = {
  size: ['medium']  // ✅ Correct
}

// For required multi-select with min=2
selectedAddons = {
  toppings: ['bacon', 'cheese']  // ✅ Correct
}
```

### Issue: Local storage not working
**Solution**: Ensure selections are being saved properly

```typescript
import { saveSelection, loadSelection } from './lib/menu/storage';

// Save after successful add to cart
saveSelection(item.id, {
  variants: selectedVariants,
  addons: selectedAddons,
  quantity,
  notes
});

// Load when modal opens
const saved = loadSelection(item.id);
if (saved) {
  setSelectedVariants(saved.variants);
  // ...
}
```

## 📚 Next Steps

1. **Review Full Documentation**: See `UNIVERSAL_MENU_SYSTEM.md` for complete details
2. **Explore Sample Data**: Check `/data/sample/universal-menu-items.json`
3. **Customize Theme**: Adjust `ThemeTokens` to match your brand
4. **Add Nutrition Info**: Include detailed nutrition data for health-conscious customers
5. **Set Up Analytics**: Track which variants and add-ons are most popular

## 💡 Pro Tips

1. **Use descriptive choice IDs**: `'large'` instead of `'l'` makes debugging easier
2. **Set sensible defaults**: Mark most popular option as `default: true`
3. **Add descriptions to expensive choices**: Help justify the price increase
4. **Use max constraints wisely**: Don't overwhelm users with too many options
5. **Test on mobile**: Most orders come from mobile devices
6. **Provide placeholder text**: Guide users on what to write in notes field
7. **Mark sold out items early**: Better UX than failing at checkout

## 🎯 Production Checklist

- [ ] All prices in cents (not dollars)
- [ ] Required groups have defaults
- [ ] Max constraints are reasonable
- [ ] Theme matches brand guidelines
- [ ] Nutrition data is accurate
- [ ] Allergen list is complete
- [ ] Images are optimized (< 100KB)
- [ ] Tested on mobile and desktop
- [ ] Validated with screen reader
- [ ] Analytics tracking in place

---

**Ready to customize your menu?** Start by copying `/data/sample/universal-menu-items.json` and modifying it for your business!
