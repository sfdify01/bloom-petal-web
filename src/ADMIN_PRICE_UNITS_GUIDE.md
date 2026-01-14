# Admin Guide: Setting Product Price Units

## Quick Start

When creating or editing a product in the Admin Dashboard (`/admin`), you can now set how the price is displayed to customers.

## Step-by-Step Guide

### 1. Access the Product Editor

**Create New Product:**
- Go to `/admin` → Products tab
- Click "New Product" button
- Fill in basic details (Name, Description, Price, Category)

**Edit Existing Product:**
- Go to `/admin` → Products tab
- Find the product in the list
- Click "Edit" button

### 2. Set the Pricing Unit

Scroll to the **"Pricing Unit"** section (below Price/Category fields).

#### Option A: Sell by Weight (Default)
```
┌─ Pricing Unit ────────────────────────┐
│ ● Pound (lb)                          │
│ ○ Each                                │
│                                       │
│ Custom label (optional):              │
│ [___________________________]         │
│                                       │
│ Preview: $18.99 / lb                  │
└───────────────────────────────────────┘
```
- Select "Pound (lb)"
- Leave custom label empty
- Customer sees: **"$18.99 / lb"**

#### Option B: Sell per Item
```
┌─ Pricing Unit ────────────────────────┐
│ ○ Pound (lb)                          │
│ ● Each                                │
│                                       │
│ Custom label (optional):              │
│ [___________________________]         │
│                                       │
│ Preview: $12.99 each                  │
└───────────────────────────────────────┘
```
- Select "Each"
- Leave custom label empty
- Customer sees: **"$12.99 each"**

#### Option C: Custom Label (Recommended for Packages)
```
┌─ Pricing Unit ────────────────────────┐
│ ○ Pound (lb)                          │
│ ● Each                                │
│                                       │
│ Custom label (optional):              │
│ [per pack___________________]         │
│                                       │
│ Preview: $16.99 per pack              │
└───────────────────────────────────────┘
```
- Select "Each" (or "Pound (lb)" if applicable)
- Type your custom text: `per pack`, `per 2 lb`, `per box`, etc.
- Maximum 64 characters
- Customer sees: **"$16.99 per pack"**

### 3. Preview Your Changes

The **Preview** box shows exactly what customers will see:
- Updates in real-time as you type
- Shows formatted price with unit
- Green text indicates pricing display

### 4. Save the Product

Click **"Save Product"** to apply your changes.

## Common Use Cases

### Meat Products (Sold by Weight)
```
Product: Ribeye Steak
Price: 18.99
Unit: ● Pound (lb)
Custom label: [empty]

→ Customer sees: "$18.99 / lb"
```

### Packaged Items
```
Product: Chicken Kebabs (6 pieces)
Price: 16.99
Unit: ● Each
Custom label: per pack

→ Customer sees: "$16.99 per pack"
```

### Pre-Portioned Meats
```
Product: Marinated Chicken Thighs
Price: 13.99
Unit: ● Each
Custom label: per 2 lb

→ Customer sees: "$13.99 per 2 lb"
```

### Jarred/Bottled Products
```
Product: Extra Virgin Olive Oil
Price: 16.99
Unit: ● Each
Custom label: [empty]

→ Customer sees: "$16.99 each"
```

### Boxed Items
```
Product: Turkish Delight
Price: 15.99
Unit: ● Each
Custom label: per box

→ Customer sees: "$15.99 per box"
```

## Best Practices

### ✅ Do This:
- **Use "lb" for:**
  - Raw meats (ribeye, ground beef, lamb chops)
  - Bulk items sold by weight
  - Cheese, dates, or other weight-based products

- **Use "each" for:**
  - Whole items (whole lamb shoulder, olive oil bottle)
  - Individual units (spice jar, honey jar)

- **Use custom labels for:**
  - Packages: "per pack" (kebabs, kofta)
  - Multi-unit portions: "per 2 lb" (marinated meats)
  - Boxes/bags: "per box", "per bag"
  - Specific quantities: "per dozen", "per 5 lb"

### ❌ Avoid This:
- Don't duplicate the product name in the label
  - ❌ "per ribeye steak"
  - ✅ Just use "/ lb"

- Don't use full sentences
  - ❌ "price is per pack of 6"
  - ✅ "per pack"

- Don't include dollar signs or numbers in label
  - ❌ "per $16.99 pack"
  - ✅ "per pack"

- Keep it short and clear
  - ❌ "per individual package containing"
  - ✅ "per pack"

## Viewing in Products List

After saving, your products list will show the unit:

```
┌────────────────────────────────────────────────────┐
│ Ribeye Steak                                       │
│ USDA Choice, grass-fed...                         │
│ Fresh Halal Meats | $18.99 / lb | halal           │
│                                    [Edit] [Delete] │
├────────────────────────────────────────────────────┤
│ Lamb Kebabs                                        │
│ Marinated, skewered...                            │
│ Prepared Foods | $19.99 per pack | halal           │
│                                    [Edit] [Delete] │
└────────────────────────────────────────────────────┘
```

## Customer View (Storefront)

Your customers will see:

**Product Card:**
```
┌─────────────────────────┐
│ [Product Image]         │
│                         │
│ Ribeye Steak  $18.99/lb │ ← Clear pricing
│ USDA Choice...          │
│                         │
│ [−] 1 [+] [Add to cart] │ ← No price clutter
└─────────────────────────┘
```

**Benefits:**
- Clear pricing information always visible
- Clean "Add to cart" button (no price)
- Professional appearance
- Easy to understand at a glance

## Troubleshooting

**Preview not updating?**
- Make sure you've selected a unit (lb or each)
- Try clicking in the custom label field

**Custom label too long?**
- Maximum 64 characters
- Keep it concise (e.g., "per pack" not "per pack of 6 pieces")

**Want to remove custom label?**
- Clear the custom label text field
- It will revert to standard format ("/ lb" or "each")

**Need to change multiple products?**
- Edit each product individually
- Changes save immediately when you click "Save Product"

## Quick Reference

| Product Type | Unit | Custom Label | Display |
|--------------|------|--------------|---------|
| Raw meat | lb | - | $18.99 / lb |
| Lamb kebab pack (6 pcs) | each | per pack | $19.99 per pack |
| 2 lb portion | each | per 2 lb | $13.99 per 2 lb |
| Rice bag (10 lbs) | each | per bag | $19.99 per bag |
| Olive oil bottle | each | - | $16.99 each |
| Turkish Delight box | each | per box | $15.99 per box |

## Need Help?

- All products default to "Pound (lb)" if not set
- The preview shows exactly what customers see
- Changes take effect immediately after saving
- Contact support if you need assistance

---

**Remember:** The goal is to make pricing crystal clear for your customers. Choose the unit type that best represents how the product is sold!
