# 🛒 Guided Checkout Enhancement

## Overview

The cart drawer has been enhanced with a guided "Next Steps" section that naturally directs users toward checkout. This improvement creates a clear, step-by-step flow from adding items to completing the order.

## What's New

### Enhanced User Flow

```
1. Add items to cart
   ↓
2. Review items in drawer
   ↓
3. Select tip (default 10%)
   ↓
4. Apply coupon (optional)
   ↓
5. Review order summary
   ↓
6. Choose Pickup or Delivery
   ↓
7. Continue to checkout with mode pre-selected
```

### New Components

1. **TipSelector** (`/components/cart/TipSelector.tsx`)
   - Clean, focused tip selection
   - 4 preset options: 10% (default), 15%, 20%, No tip
   - Keyboard navigation support
   - Scale animation on click

2. **NextStepCards** (`/components/cart/NextStepCards.tsx`)
   - Two option cards: Pickup & Delivery
   - Icon + description for each
   - Hover lift animation
   - Direct navigation to checkout with mode

### Updated Components

3. **CartDrawer** (`/components/cart/CartDrawer.tsx`)
   - Reorganized layout with clear sections
   - Default 10% tip pre-selected
   - Removed bottom CTA bar
   - Integrated guided flow

---

## Design Layout

### Section Order (Inside CartDrawer)

```
┌─────────────────────────────────────┐
│ Header: "Your Order" + Item Count  │
├─────────────────────────────────────┤
│                                     │
│ 📦 Cart Items                       │
│ [Item 1]                            │
│ [Item 2]                            │
│                                     │
│ ────────────────────────────────    │
│                                     │
│ 1️⃣ Tip Selection                   │
│ "Support the team"                  │
│ [10%] [15%] [20%] [No tip]         │
│                                     │
│ 🎟️ Promo Code                       │
│ [Input] [Apply]                     │
│                                     │
│ ────────────────────────────────    │
│                                     │
│ 2️⃣ Order Summary                   │
│ Subtotal        $24.00              │
│ Tax             $2.10               │
│ Tip             $2.40               │
│ Total           $28.50              │
│ (Tax and fees based on location)   │
│                                     │
│ ────────────────────────────────    │
│                                     │
│ 3️⃣ Next Step                        │
│ ┌──────────┐  ┌──────────┐         │
│ │ 🛍️ Pickup│  │ 🚗 Delivery│        │
│ │ 15-20min │  │ DoorDash  │         │
│ │ [Button] │  │ [Button]  │         │
│ └──────────┘  └──────────┘         │
│                                     │
│ Prefer to dine in? View locations. │
│                                     │
└─────────────────────────────────────┘
```

---

## Component Details

### TipSelector

**Location:** `/components/cart/TipSelector.tsx`

**Props:**
```typescript
{
  tipPercentage: number;
  onSelectTip: (percentage: number) => void;
  brandColor?: string;
}
```

**Features:**
- ✅ 4 preset buttons in horizontal grid
- ✅ Selected state with brand color fill
- ✅ White text on selected button
- ✅ Border outline on unselected
- ✅ Keyboard navigation (Arrow Left/Right)
- ✅ Scale animation on tap (0.95)
- ✅ Focus ring for accessibility
- ✅ aria-pressed state

**Tip Options:**
1. **10%** - Default selected
2. **15%** - Popular choice
3. **20%** - Generous tip
4. **No tip** - Opt out

**Keyboard Interactions:**
- `→` Arrow Right: Select next option
- `←` Arrow Left: Select previous option
- `Enter`/`Space`: Activate button
- `Tab`: Navigate between buttons

**Visual States:**
```css
Selected:
- Background: Brand color (#B64D2E)
- Text: White
- Shadow: Medium
- Border: None

Unselected:
- Background: White
- Text: Gray-900
- Border: Gray-300
- Hover: Gray-400 border
```

---

### NextStepCards

**Location:** `/components/cart/NextStepCards.tsx`

**Props:**
```typescript
{
  onContinue: (mode: 'pickup' | 'delivery') => void;
  onViewLocations: () => void;
  brandColor?: string;
}
```

**Features:**
- ✅ Two option cards (Pickup & Delivery)
- ✅ Icon circles with brand color background
- ✅ Emoji + title header
- ✅ Descriptive text
- ✅ Primary action button
- ✅ Hover lift animation (y: -2px)
- ✅ Hover shadow increase
- ✅ Click selects and navigates
- ✅ Responsive: side-by-side → stacked
- ✅ Secondary "dine in" link

**Pickup Card:**
```
┌──────────────────────┐
│  [🛍️ Icon]           │
│  🛍️ Pickup           │
│  Ready in 15-20 min  │
│                      │
│  [Continue Button]   │
└──────────────────────┘
```

**Delivery Card:**
```
┌──────────────────────┐
│  [🚗 Icon]           │
│  🚗 Delivery         │
│  By DoorDash/Uber    │
│                      │
│  [Continue Button]   │
└──────────────────────┘
```

**Card Structure:**
1. **Icon Circle**
   - 40x40px rounded-full
   - Brand color at 15% opacity background
   - Icon in brand color

2. **Header**
   - Emoji (larger) + Title (medium weight)
   - Flex row with gap

3. **Description**
   - Small text, gray-600
   - 2 lines max

4. **Button**
   - Full width
   - Brand color background
   - White text
   - "Continue to [Mode] Details"

**Responsive:**
- **Desktop (≥768px):** 2 columns, side-by-side
- **Tablet (≥640px):** 2 columns, narrower
- **Mobile (<640px):** 1 column, stacked

**Animations:**
```typescript
// Card entrance
initial={{ opacity: 0, y: 10 }}
animate={{ opacity: 1, y: 0 }}
transition={{ delay: index * 0.1 }}

// Hover
whileHover={{ 
  y: -2, 
  boxShadow: '0 8px 16px rgba(0,0,0,0.1)' 
}}
```

**Secondary CTA:**
- Located below cards
- Small text with MapPin icon
- Underline on hover
- Links to `/contact` (locations)

---

## User Interactions

### Tip Selection

**Default Behavior:**
- 10% is pre-selected when cart has items
- Updates totals immediately on change
- No custom tip option (removed for simplicity)
- Keyboard accessible

**State Management:**
```typescript
// Auto-select 10% on mount
useEffect(() => {
  if (items.length > 0 && tipPercentage === 0) {
    setTipPercentage(10);
  }
}, [items.length]);

// Handle selection
const handleTipSelect = (value: number) => {
  setTipPercentage(value);
  setCustomTip(0); // Clear custom if any
};
```

### Next Step Selection

**Flow:**
1. User clicks on card or button
2. Selected state shows briefly (border color)
3. Drawer closes with animation
4. Navigate to `/checkout?mode={pickup|delivery}`
5. Checkout page reads mode from query param

**Navigation:**
```typescript
const handleContinue = (mode: 'pickup' | 'delivery') => {
  closeDrawer();
  onNavigate(`/checkout?mode=${mode}`);
};
```

**Query Parameter:**
- Pickup: `/checkout?mode=pickup`
- Delivery: `/checkout?mode=delivery`

### Order Summary

**Live Updates:**
- Subtotal: Sum of all items
- Tax: 8.75% of subtotal (after coupon)
- Tip: Calculated from selected percentage
- Total: Sum of all above

**Coupon Integration:**
- WELCOME10 = 10% off subtotal
- Applied before tax calculation
- Green badge when applied
- Updates all totals instantly

---

## Styling

### Colors

**Brand Color:** `#B64D2E`

**Usage:**
- Selected tip button background
- Next step card icon circles (15% opacity)
- Next step card icons
- Action button backgrounds
- Hover states
- Focus rings

**Neutral Palette:**
- White: `#FFFFFF` - Backgrounds
- Gray-900: `#111827` - Text
- Gray-600: `#4B5563` - Secondary text
- Gray-300: `#D1D5DB` - Borders
- Gray-200: `#E5E7EB` - Dividers
- Gray-100: `#F3F4F6` - Subtle backgrounds

### Typography

**Headings:**
- Section titles: 14px (text-sm) font-medium
- Card titles: 16px (text-base) font-medium
- Summary heading: 14px font-medium

**Body:**
- Descriptions: 14px (text-sm)
- Button text: 14px (text-sm) font-medium
- Meta text: 12px (text-xs)

### Spacing

**Sections:**
- Between sections: 24px (my-6)
- Separator height: 1px
- Card padding: 16px (p-4)
- Section margin-bottom: 24px (mb-6)

**Components:**
- Tip buttons gap: 8px (gap-2)
- Next step cards gap: 12px (gap-3)
- Icon to text: 8px (gap-2)
- Button padding: 10px 16px

### Borders & Shadows

**Borders:**
- Unselected tip: 1px solid gray-300
- Card border: 2px solid gray-200
- Selected card: 2px solid brand-color
- Rounded corners: 12px (rounded-xl)
- Button corners: 8px (rounded-lg)

**Shadows:**
- Card hover: `0 8px 16px rgba(0,0,0,0.1)`
- Selected tip: medium shadow
- Button: none (solid colors)

---

## Accessibility

### Keyboard Navigation

**Tip Selector:**
```
Tab: Focus tip buttons
Arrow Left/Right: Navigate options
Enter/Space: Select option
```

**Next Step Cards:**
```
Tab: Focus cards
Enter/Space: Activate selection
Tab: Move to secondary link
```

### ARIA Attributes

**Tip Buttons:**
```html
<button
  aria-label="Tip 10%"
  aria-pressed="true"
  tabIndex={0}
>
```

**Option Cards:**
```html
<div
  role="button"
  aria-label="Select Pickup option"
  tabIndex={0}
  onKeyDown={handleKeyDown}
>
```

### Focus States

- ✅ Visible focus rings on all interactive elements
- ✅ 2px offset from element
- ✅ Brand color for consistency
- ✅ High contrast for visibility

### Screen Readers

- ✅ Clear button labels
- ✅ State announcements (aria-pressed)
- ✅ Descriptive link text
- ✅ Heading hierarchy maintained

---

## Responsive Design

### Mobile (<768px)

**Layout:**
- Full-width drawer (bottom sheet)
- Tip buttons: 4 columns, equal width
- Next step cards: Stacked (1 column)
- Larger touch targets (44px minimum)
- Scrollable content area

**Specific Adjustments:**
```css
.tip-button { min-height: 44px }
.next-step-card { width: 100% }
.card-button { height: 44px }
```

### Tablet (768px-1023px)

**Layout:**
- Drawer width: 420px (right panel)
- Tip buttons: 4 columns
- Next step cards: 2 columns
- Side-by-side cards
- Fixed drawer height

### Desktop (≥1024px)

**Layout:**
- Same as tablet
- More padding around cards
- Hover states more prominent
- Pointer cursor on interactive elements

---

## Integration

### With Checkout Page

The checkout page should read the `mode` query parameter:

```typescript
// In Checkout component
const urlParams = new URLSearchParams(window.location.search);
const mode = urlParams.get('mode') || 'pickup';

// Pre-select the fulfillment tab
const [selectedTab, setSelectedTab] = useState(mode);
```

**Expected Behavior:**
1. User selects Pickup in cart
2. Navigates to `/checkout?mode=pickup`
3. Checkout opens with "Pickup" tab active
4. User completes pickup details
5. Proceeds to payment

### With Cart State

The cart drawer uses the `useCart` hook:

```typescript
const {
  items,
  totals,
  tipPercentage,
  setTipPercentage,
  // ... other cart functions
} = useCart();
```

**Tip Persistence:**
- Tip selection is stored in cart context
- Persists while drawer is open
- Resets on page refresh (intentional)
- Can be changed before checkout

---

## Testing Scenarios

### Happy Path
1. ✅ Add items to cart
2. ✅ Open cart drawer
3. ✅ See 10% tip pre-selected
4. ✅ Review order summary
5. ✅ Click "Pickup" card
6. ✅ Navigate to checkout with mode=pickup
7. ✅ Complete order

### Tip Selection
1. ✅ Default to 10%
2. ✅ Change to 15% → totals update
3. ✅ Change to 20% → totals update
4. ✅ Change to No tip → totals update
5. ✅ Use keyboard navigation
6. ✅ Focus states visible

### Next Steps
1. ✅ Click Pickup card → navigate
2. ✅ Click Delivery card → navigate
3. ✅ Click card button → navigate
4. ✅ Click card area → navigate
5. ✅ Hover shows lift animation
6. ✅ Click "dine in" link → navigate to contact

### Responsive
1. ✅ Mobile: cards stack vertically
2. ✅ Tablet: cards side-by-side
3. ✅ Desktop: cards side-by-side
4. ✅ Touch targets adequate size
5. ✅ Scrolling works properly

### Edge Cases
1. ✅ Empty cart → show empty state
2. ✅ One item → tip calculated correctly
3. ✅ Coupon applied → tip on discounted total
4. ✅ No tip selected → $0 tip in summary
5. ✅ Rapid clicking → navigation works

---

## Benefits

### User Experience

1. **Clarity:** Clear path from cart to checkout
2. **Guidance:** No ambiguity on next steps
3. **Efficiency:** Fewer clicks to complete order
4. **Confidence:** See all costs before committing
5. **Choice:** Easy comparison of pickup vs delivery

### Business Value

1. **Conversion:** Higher completion rates
2. **Tips:** Default 10% increases tip frequency
3. **Mode Selection:** Users pre-commit to fulfillment type
4. **Reduced Friction:** Smooth transition to checkout
5. **Professional:** Modern, polished experience

### Technical

1. **Reusable:** Components can be used elsewhere
2. **Maintainable:** Clear separation of concerns
3. **Testable:** Each component isolated
4. **Accessible:** WCAG compliant
5. **Performant:** Minimal re-renders

---

## Future Enhancements

### Phase 1: Advanced Tips
- [ ] Custom tip amount option
- [ ] Tip history/suggestions
- [ ] "Round up" option
- [ ] Tip calculator preview

### Phase 2: Fulfillment
- [ ] Estimated time for each mode
- [ ] Real-time delivery fee calculation
- [ ] Store availability check
- [ ] Distance-based recommendations

### Phase 3: Personalization
- [ ] Remember last selected mode
- [ ] Favorite order reorder
- [ ] Scheduled orders
- [ ] Saved addresses

### Phase 4: Social Proof
- [ ] "Most popular choice" badge
- [ ] "X% of customers tip Y%"
- [ ] Order volume indicators
- [ ] Peak time warnings

---

## Quick Reference

### Add to Cart → Navigate to Checkout

```typescript
// 1. Add item to cart (triggers drawer open)
addItem({
  sku: 'item-123',
  name: 'Pizza',
  price: 1499, // cents
  qty: 1,
});

// 2. User selects tip (default 10%)
setTipPercentage(10);

// 3. User clicks "Pickup"
handleContinue('pickup');

// 4. Navigate with mode
onNavigate('/checkout?mode=pickup');
```

### Read Mode in Checkout

```typescript
const urlParams = new URLSearchParams(window.location.search);
const mode = urlParams.get('mode') || 'pickup';
```

### Update Totals

```typescript
// Tip updates totals automatically
setTipPercentage(15); // Totals recalculate

// Check updated totals
console.log(totals.tips); // New tip amount
console.log(totals.grand_total); // New total
```

---

## Troubleshooting

### Tip Not Pre-selecting

**Check:**
1. Items in cart? (required for tip)
2. useEffect running?
3. tipPercentage state updating?
4. TipSelector receiving prop?

**Fix:**
```typescript
useEffect(() => {
  if (items.length > 0 && tipPercentage === 0) {
    setTipPercentage(10);
  }
}, [items.length]);
```

### Cards Not Navigating

**Check:**
1. onNavigate prop passed?
2. Mode parameter correct?
3. closeDrawer called?
4. Route exists?

**Fix:**
```typescript
const handleContinue = (mode: 'pickup' | 'delivery') => {
  closeDrawer();
  setTimeout(() => {
    onNavigate(`/checkout?mode=${mode}`);
  }, 100);
};
```

### Animations Not Working

**Check:**
1. Framer Motion imported?
2. motion components used?
3. AnimatePresence wrapping?
4. Initial/animate props set?

**Fix:**
```typescript
import { motion } from 'motion/react';

<motion.button
  whileTap={{ scale: 0.95 }}
  whileHover={{ y: -2 }}
>
```

---

**Your guided checkout flow is ready!** 🎉

Users now have a clear, natural path from cart to checkout with intelligent defaults and helpful guidance.
