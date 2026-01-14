# 🛒 Native Cart System Guide

## Overview

The Tabsy cart system provides a modern, native shopping cart experience with:
- **Floating cart button** with item count badge
- **Responsive drawer** - bottom sheet on mobile, right panel on desktop
- **Full cart page** at `/cart`
- **LocalStorage persistence** - cart survives page refreshes
- **React Context** - centralized state management
- **Smooth animations** - Framer Motion powered

## Architecture

### State Management
Location: `/lib/cart/useCart.ts`

**CartProvider Context:**
- Wraps the entire app in `App.tsx`
- Provides cart state to all components
- Persists to localStorage automatically
- Manages drawer open/close state

**Cart Item Structure:**
```typescript
type CartItem = {
  id: string;            // Unique line ID
  sku: string;           // Product SKU
  name: string;          // Item name
  price: number;         // Price in CENTS
  qty: number;           // Quantity
  image?: string;        // Image URL
  mods?: Array<{        // Modifiers
    id: string;
    name: string;
    price?: number;      // In cents
  }>;
  note?: string;         // Special instructions
};
```

**Totals Structure:**
```typescript
type CartTotals = {
  subtotal: number;      // In cents
  tax: number;           // In cents (8.75%)
  fees: number;          // Service fees
  tips: number;          // Tip amount
  grand_total: number;   // Total in cents
};
```

### Hook API

```typescript
const {
  items,              // CartItem[]
  totals,             // CartTotals
  isOpen,             // boolean - drawer state
  addItem,            // (item: Omit<CartItem, 'id'>) => void
  removeItem,         // (id: string) => void
  setQty,             // (id: string, qty: number) => void
  clear,              // () => void
  openDrawer,         // () => void
  closeDrawer,        // () => void
  couponCode,         // string
  applyCoupon,        // (code: string) => void
  removeCoupon,       // () => void
  tipPercentage,      // number
  setTipPercentage,   // (percent: number) => void
  customTip,          // number (in cents)
  setCustomTip,       // (amount: number) => void
} = useCart();
```

### Utility Functions

```typescript
// Format cents to currency string
formatPrice(cents: number): string  // Returns "$X.XX"

// Get total item quantity
getTotalQty(items: CartItem[]): number
```

## Components

### 1. CartButton
**Location:** `/components/cart/CartButton.tsx`

**Purpose:** Floating action button that opens cart drawer

**Features:**
- Fixed position bottom-right
- Item count badge (animated)
- Auto-hides when cart is empty
- Hidden on `/cart` and `/checkout` pages
- Scales in with spring animation

**Props:**
```typescript
{
  brandColor?: string;  // Default: #B64D2E
}
```

**Positioning:**
- Mobile: `bottom-20` (above sticky action bar)
- Desktop: `bottom-6`
- Always `right-4`

---

### 2. CartDrawer
**Location:** `/components/cart/CartDrawer.tsx`

**Purpose:** Modal drawer for quick cart review and checkout

**Features:**
- **Mobile:** Bottom sheet, 88vh max height, drag handle
- **Desktop:** Right-side panel, 420px width, full height
- **Animations:** Slide in/out with spring physics
- **Backdrop:** Semi-transparent, closes on click
- **Keyboard:** ESC to close, focus trapped
- **Sections:**
  1. Header (title, item count, close button)
  2. Items list (scrollable)
  3. Tip selector (0%, 10%, 15%, 20%, custom)
  4. Coupon input (WELCOME10 for 10% off)
  5. Order summary
  6. Checkout CTA

**Props:**
```typescript
{
  brandColor?: string;
  onNavigate: (path: string) => void;
}
```

**Behavior:**
- Opens automatically when item added
- Prevents body scroll when open
- Responsive to screen size changes

---

### 3. CartLineItem
**Location:** `/components/cart/CartLineItem.tsx`

**Purpose:** Individual cart item row

**Features:**
- Thumbnail image (16x16 rounded)
- Item name and unit price
- Modifiers displayed below name
- Special note indicator (icon + text)
- Quantity stepper (-, number, +)
- Remove button (trash icon)
- Line total (right-aligned)

**Props:**
```typescript
{
  item: CartItem;
  onQtyChange: (id: string, qty: number) => void;
  onRemove: (id: string) => void;
}
```

**Validation:**
- Minimum quantity: 1 (decrease button disabled)
- No maximum quantity
- Remove shows trash icon

---

### 4. CartSummary
**Location:** `/components/cart/CartSummary.tsx`

**Purpose:** Order totals breakdown

**Features:**
- Subtotal, tax, fees, tips rows
- Grand total (larger, bold)
- Optional children (legal text)
- Conditionally shows zero values

**Props:**
```typescript
{
  totals: CartTotals;
  children?: ReactNode;  // Small text below total
}
```

**Layout:**
- Label on left (gray)
- Value on right (black)
- Border above total
- 2px spacing between rows

---

### 5. EmptyCartState
**Location:** `/components/cart/EmptyCartState.tsx`

**Purpose:** Empty state when cart has no items

**Features:**
- Large shopping bag icon (brand colored)
- Friendly message
- Primary CTA: "Browse Menu"
- Secondary link: "See popular items"
- Centered layout

**Props:**
```typescript
{
  onBrowseMenu: () => void;
  onViewPopular?: () => void;
  brandColor?: string;
}
```

---

## Pages

### Full Cart Page
**Location:** `/pages/Cart.tsx`

**Purpose:** Dedicated cart page at `/cart`

**Features:**
- Breadcrumb navigation (back to menu)
- Item count in header
- "Clear all" button
- Items in card section
- Summary in separate card
- Fixed bottom CTA bar:
  - "Continue Shopping" (outline)
  - "Checkout" (primary)

**Layout:**
- Max width: 768px (3xl)
- Centered on page
- Gray background
- White cards with shadows
- 32px bottom padding (for fixed footer)

---

## User Flows

### Adding Items
1. User clicks item on menu
2. Modal opens with item details
3. User adjusts quantity, adds note
4. User clicks "Add to Cart"
5. Toast notification appears
6. Cart drawer auto-opens
7. Item appears in list
8. Floating cart button shows badge

### Reviewing Cart
**Via Drawer:**
1. Click floating cart button
2. Drawer slides up/in
3. Review items, adjust quantities
4. Add tip, apply coupon
5. Click "Continue Checkout"

**Via Page:**
1. Navigate to `/cart`
2. See full-page layout
3. Adjust items
4. Click "Checkout" button

### Checkout Flow
1. From drawer or cart page
2. Navigate to `/checkout`
3. Cart drawer auto-closes
4. Cart button hides on checkout page
5. Proceed with checkout

---

## Features

### Tip System
**Preset Options:**
- No tip (0%)
- 10%
- 15%
- 20%

**Custom Tip:**
- Click "Custom amount"
- Enter dollar amount
- Click "Apply"
- Converts to cents internally

**Calculation:**
- Percentage tips based on subtotal
- Custom tips are flat amounts
- Only one active at a time
- Updates grand total instantly

### Coupon System
**Mock Coupon:**
- Code: `WELCOME10`
- Discount: 10% off subtotal
- Single use per cart

**UI Flow:**
1. Enter code in input
2. Click "Apply" or press Enter
3. Code validated (case-insensitive)
4. If valid: green badge shows
5. Subtotal recalculates
6. "Remove" button appears
7. Invalid codes: no feedback (mock)

**Calculation:**
- Applied before tax
- Affects subtotal only
- Tax calculated on discounted amount

### Tax Calculation
- Rate: 8.75%
- Applied to subtotal (after coupon)
- Calculated in cents
- Shown in summary

---

## Responsive Behavior

### Mobile (<768px)
**Drawer:**
- Bottom sheet
- Slides up from bottom
- 88vh max height
- Rounded top corners (3xl)
- Drag handle visible
- Covers most of screen

**Cart Button:**
- Bottom: 80px (above action bar)
- Right: 16px
- 56px circle

**Cart Page:**
- Full width minus padding
- Single column layout
- Fixed bottom bar
- Scrollable content

### Desktop (≥768px)
**Drawer:**
- Right-side panel
- Slides in from right
- Full height
- 420px width
- No drag handle
- Doesn't cover full screen

**Cart Button:**
- Bottom: 24px
- Right: 16px
- 56px circle

**Cart Page:**
- Max 768px width
- Centered
- Two-column button layout
- More whitespace

---

## Accessibility

### Keyboard Navigation
- **Tab:** Navigate through items
- **Enter/Space:** Activate buttons
- **Escape:** Close drawer
- **Arrow keys:** Adjust quantities (when focused)

### Screen Readers
- `aria-modal="true"` on drawer
- `aria-labelledby` for dialog title
- `aria-label` on all icon buttons:
  - "Increase quantity"
  - "Decrease quantity"
  - "Remove item"
  - "Close cart"
  - "Shopping cart with X items"

### Focus Management
- Focus trapped in drawer when open
- Return focus to trigger on close
- Visible focus indicators
- Logical tab order

### Visual
- High contrast text
- Color not sole indicator
- Icon + text labels
- Disabled states visible
- Error states clear

---

## Animations

### Cart Button
**Entrance:**
- Scale from 0 to 1
- Opacity 0 to 1
- Spring physics
- Stiffness: 300
- Damping: 25

**Badge:**
- Scale from 0 to 1
- Instant on count change

### Drawer
**Open:**
- Mobile: translateY(100%) to 0
- Desktop: translateX(100%) to 0
- Spring transition
- Damping: 30
- Stiffness: 300

**Backdrop:**
- Opacity 0 to 1
- Duration: 200ms
- Ease out

**Close:**
- Reverse of open
- Same timing

### Cart Page
**Items:**
- Fade in + slide up
- Stagger: 100ms per item
- Duration: 300ms

---

## State Persistence

### localStorage
**Key:** `tabsy-cart`

**Stored Data:**
```json
[
  {
    "id": "line-1234567890-abc123",
    "sku": "item-1",
    "name": "Margherita Pizza",
    "price": 1499,
    "qty": 2,
    "image": "https://...",
    "mods": [],
    "note": "Extra cheese"
  }
]
```

**Behavior:**
- Saves on every cart change
- Loads on app mount
- Survives page refresh
- Cleared on browser close (session)
- Cleared on "Clear cart"

**Tip & Coupon:**
- NOT persisted (reset on refresh)
- User must re-apply
- Prevents stale discounts

---

## Price Formatting

### Display Format
All prices shown as: `$XX.XX`

**Examples:**
- 1499 cents → "$14.99"
- 100 cents → "$1.00"
- 50 cents → "$0.50"
- 1000000 cents → "$10,000.00" (no comma implemented)

### Internal Storage
All prices in **cents** (integers):
- Avoids floating-point errors
- Precise calculations
- Easy math operations
- Convert on display only

### Conversion
```typescript
// To cents
const cents = Math.round(dollars * 100);

// To dollars
const dollars = cents / 100;

// To display
const display = `$${(cents / 100).toFixed(2)}`;
```

---

## Integration Points

### Menu Page
**Adding Items:**
```typescript
// In MenuItemModal
addItem({
  sku: item.id,
  name: item.name,
  price: Math.round(item.price * 100), // $ to cents
  qty: quantity,
  image: imageUrl,
  note: note || undefined,
  mods: selectedMods || undefined,
});
```

**Opening Drawer:**
- Automatic on `addItem()`
- Or manual: `openDrawer()`

### Checkout Page
**Reading Cart:**
```typescript
const { items, totals } = useCart();

// Submit order with cart data
const order = {
  items: items.map(item => ({
    sku: item.sku,
    qty: item.qty,
    mods: item.mods,
    note: item.note,
  })),
  totals,
};
```

**After Checkout:**
```typescript
// Clear cart on successful order
clear();
```

---

## Customization

### Brand Color
Change throughout:
```typescript
<CartButton brandColor="#YOUR_COLOR" />
<CartDrawer brandColor="#YOUR_COLOR" />
```

Used for:
- Cart button background
- Checkout CTA background
- Empty state icon background
- Active tip/coupon indicators

### Copy Changes
All text in components as constants:

**CartDrawer:**
- Header: "Your Order"
- Empty: "Your cart is empty"
- Tip: "Support the team"
- Coupon: "Promo code"
- CTA: "Continue Checkout"

**EmptyCartState:**
- Message: "Your cart is empty"
- Description: "Add some delicious items..."
- CTA: "Browse Menu"
- Secondary: "See popular items"

**Cart Page:**
- Title: "Cart"
- Clear: "Clear all"
- Summary: "Order Summary"
- CTA: "Checkout" / "Continue Shopping"

### Tax Rate
Change in `/lib/cart/useCart.ts`:
```typescript
const TAX_RATE = 0.0875; // 8.75% → Change here
```

### Service Fees
Currently `0`, add by changing:
```typescript
const SERVICE_FEE = 50; // 50 cents = $0.50
```

---

## Testing Scenarios

### Happy Path
1. Add 3 different items
2. Adjust quantities
3. Add special note to one
4. Apply tip (15%)
5. Apply coupon (WELCOME10)
6. Review totals
7. Proceed to checkout

### Edge Cases
1. **Empty cart:**
   - See empty state
   - Click browse menu
   - Return to menu

2. **Single item:**
   - Add one item
   - Try to decrease below 1
   - Button disabled

3. **Remove all:**
   - Add items
   - Remove one by one
   - Last item shows empty state
   - OR click "Clear all"

4. **Invalid coupon:**
   - Enter "INVALID"
   - Click apply
   - Nothing happens (mock)

5. **Custom tip:**
   - Enter invalid number
   - Enter negative
   - Enter huge amount
   - Validation needed (TODO)

6. **Page refresh:**
   - Add items
   - Refresh page
   - Items persist
   - Tip/coupon reset

7. **Drawer interactions:**
   - Open drawer
   - Click backdrop → closes
   - Press ESC → closes
   - Click X → closes
   - Scroll items list
   - Interact with controls

---

## Known Limitations

### Mock Coupons
- Only `WELCOME10` works
- No validation messages
- No expiry dates
- No usage limits

### Custom Tips
- No validation on input
- Can enter negative (bug)
- No maximum limit
- No persistence

### Images
- From menu items
- No upload capability
- Placeholder if missing
- Fixed size (16x16)

### Modifiers
- Simple structure
- No option groups
- No required selections
- Price only (no quantity)

---

## Future Enhancements

### v2 Features
- [ ] Saved carts (user accounts)
- [ ] Recently removed items (undo)
- [ ] Recommended items (upsell)
- [ ] Scheduled orders
- [ ] Recurring orders
- [ ] Gift cards
- [ ] Split payments
- [ ] Group orders
- [ ] Favorites/reorder

### Technical Debt
- [ ] Add custom tip validation
- [ ] Persist tip selection
- [ ] Real coupon API
- [ ] Error boundaries
- [ ] Loading states
- [ ] Optimistic updates
- [ ] Unit tests
- [ ] E2E tests

---

## Troubleshooting

### Cart not persisting
**Check:**
1. Browser localStorage enabled?
2. Incognito mode? (separate storage)
3. Console errors?
4. CartProvider wrapping app?

### Drawer not opening
**Check:**
1. `isOpen` state in context?
2. Animations working?
3. Z-index conflicts?
4. Event handlers firing?

### Calculations wrong
**Check:**
1. All prices in cents?
2. Tax rate correct?
3. Coupon applied correctly?
4. Rounding issues?

### Styling broken
**Check:**
1. Tailwind classes loading?
2. Brand color prop passed?
3. Responsive breakpoints?
4. CSS conflicts?

---

## Quick Reference

### Add Item
```typescript
addItem({
  sku: 'item-123',
  name: 'Pizza',
  price: 1499, // cents
  qty: 1,
});
```

### Open/Close Drawer
```typescript
openDrawer();
closeDrawer();
```

### Update Quantity
```typescript
setQty('line-id', 2);
```

### Remove Item
```typescript
removeItem('line-id');
```

### Clear Cart
```typescript
clear();
```

### Apply Coupon
```typescript
applyCoupon('WELCOME10');
```

### Set Tip
```typescript
setTipPercentage(15); // 15%
// OR
setCustomTip(500); // $5.00 in cents
```

---

**Your native cart system is ready!** 🎉
