# Upsell + Star Rewards Visual Guide

## Component Hierarchy

```
SmartCart (Desktop Drawer)
├── CheckoutStepReview
│   ├── Header ("Your Cart")
│   ├── Progress (Step 1 of 3)
│   ├── Content Area (Scrollable)
│   │   ├── SmartCartLine (for each item)
│   │   ├── Divider
│   │   ├── AIMenuRecommendations ← UPSELL SECTION
│   │   │   ├── Header ("You'll love these too ❤️")
│   │   │   └── Grid of recommendation cards
│   │   │       └── Each card:
│   │   │           ├── Image
│   │   │           ├── Name
│   │   │           ├── Price
│   │   │           └── [Add] Button ← Triggers animation
│   │   ├── FulfillmentSelector
│   │   ├── SmartTipSelector
│   │   ├── Order Summary Box
│   │   └── StarsRewardBox ← REWARDS SECTION
│   │       ├── Star icon + count
│   │       ├── Encouragement message
│   │       ├── Progress bar (animated)
│   │       └── Info text
│   └── Footer ([Continue to Checkout])
```

---

## 🎯 Upsell Interaction Flow

### Before Click
```
┌─────────────────────────────────────┐
│ You'll love these too ❤️            │
│ Carefully selected to complement... │
├─────────────────────────────────────┤
│  ┌────────┐  ┌────────┐  ┌────────┐│
│  │ [IMG]  │  │ [IMG]  │  │ [IMG]  ││
│  │Garlic  │  │Caesar  │  │Tiramisu││
│  │Bread   │  │Salad   │  │        ││
│  │$5.99   │  │$8.99   │  │$7.99   ││
│  │┌──────┐│  │┌──────┐│  │┌──────┐││
│  ││ Add  ││  ││ Add  ││  ││ Add  │││ ← Brand color
│  │└──────┘│  │└──────┘│  │└──────┘││
│  └────────┘  └────────┘  └────────┘│
└─────────────────────────────────────┘
```

### On Click: Garlic Bread
```
Step 1: Button State Change
┌──────┐          ┌─────────┐
│ Add  │   →      │ ✓ Added │ (Green, 2 seconds)
└──────┘          └─────────┘

Step 2: Toast Appears (top-right)
┌────────────────────────────────┐
│ ✅ Garlic Bread added to your  │
│    order                       │
└────────────────────────────────┘

Step 3: Fly Animation (600ms)
[IMG] ─────→ ↗ ─────→ ·   (Shrinks + rotates)
From button   Toward cart  Fades out

Step 4: Cart Updates
Subtotal: $45.00 → $50.99  (+$5.99)
Tax:      $3.99  → $4.51   (Recalculated)
Total:    $48.99 → $55.50

Step 5: Stars Update (see below)
```

---

## ⭐ Star Rewards Display

### Example 1: Low Progress ($25.00 order)
```
┌─────────────────────────────────────────────┐
│ ⭐ You'll earn 250 Stars!            🎁     │
│ Earn 250 more for a free treat 🎁          │
│                                             │
│ Progress to next reward            50%     │
│ ████████████░░░░░░░░░░░░░                  │
│ 250 stars                      500 stars   │
│                                             │
│ Redeem stars for free items and exclusive  │
│ perks on your next visit                   │
└─────────────────────────────────────────────┘
         ↑ Amber gradient background
```

### Example 2: Almost There ($47.50 order)
```
┌─────────────────────────────────────────────┐
│ ⭐ You'll earn 475 Stars!            🎁     │
│ You're almost there! 25 more ⭐            │
│                                             │
│ Progress to next reward            95%     │
│ ███████████████████████░                   │← Shine effect
│ 475 stars                      500 stars   │  slides across
│                                             │
│ Redeem stars for free items and exclusive  │
│ perks on your next visit                   │
└─────────────────────────────────────────────┘
```

### Example 3: Milestone Hit! ($52.00 order)
```
┌─────────────────────────────────────────────┐
│ ⭐ You'll earn 520 Stars!            🎁     │
│ 🎉 Reward unlocked! Claim next time        │
│        ✨    ✨    ✨    ✨                 │← Confetti!
│    ✨    Progress to next reward   100%   ✨│  12 sparkles
│ ████████████████████████████               │  exploding
│ 520 stars                      500 stars   │
│        ✨    ✨    ✨    ✨                 │
│ Redeem stars for free items and exclusive  │
│ perks on your next visit                   │
└─────────────────────────────────────────────┘
```

---

## 🎨 Color Palette

### Upsell Section
- **Background:** `bg-gray-50` + `border-gray-100`
- **Cards:** `bg-white` + `border-gray-200`
- **Add Button:** `brandColor` (dynamic)
- **Added State:** `bg-green-600`
- **Text:** `text-gray-800` (name), `text-gray-500` (price)

### Star Rewards Section
- **Border:** `border-2 border-amber-200`
- **Background:** `gradient from-amber-50 to-orange-50`
- **Star Icon:** `fill-amber-400 text-amber-400`
- **Text:** `text-amber-900` (bold), `text-amber-700` (message)
- **Progress Bar:**
  - Track: `bg-amber-100`
  - Fill: `gradient from-amber-400 to-orange-400`
  - Shine: `bg-white/40`
- **Gift Icon:** `text-amber-600`

---

## 🎬 Animation Specifications

### Fly-to-Cart
```
Property          | Start              | End
------------------|--------------------|-----------------
position          | button center      | fixed
transform         | scale(1)           | translate(250px, -200px)
                  | rotate(0deg)       | scale(0) rotate(360deg)
opacity           | 1                  | 0
duration          | 600ms              |
easing            | cubic-bezier(0.4, 0, 0.2, 1)
z-index           | 9999               |
border-radius     | 8px                |
box-shadow        | 0 4px 20px rgba(0,0,0,0.2)
```

### Button State Change
```
State: Default
- Background: brandColor
- Scale: 1
- Hover: scale(1.03)
- Active: scale(0.98)

State: Added (2 seconds)
- Background: #059669 (green-600)
- Icon: Check (w-3.5 h-3.5)
- Text: "Added ✓"
- Initial scale: 0.8 → 1 (motion.span)
```

### Star Count-Up
```
Duration: 500ms
Steps: 20
Update interval: 25ms
Easing: Linear
Visual effect: Smooth number change
Trigger: Scale(1.2) → Scale(1) on key change
```

### Progress Bar Fill
```
Initial: width: 0%
Animate to: width: {progressPercent}%
Duration: 500ms
Easing: ease-out
Shine overlay:
  - Infinite loop
  - translate(-100% → 200%)
  - Duration: 2s
  - Repeat delay: 1s
```

### Confetti Burst (when hitting 500 stars)
```
Particles: 12 Sparkles icons
Start position: Center (50%, 50%)
End positions: Random (±50% x/y)
Scale: 0 → 1 → 0
Rotate: Random 0-360deg
Duration: 1.5s
Stagger: 0.1s per particle
Color: brandColor
Auto-cleanup: 3s
```

---

## 📱 Responsive Behavior

### Desktop (≥1024px)
- **Upsell cards:** 3 columns (`grid-cols-3`)
- **Cart drawer:** Fixed right, width `var(--drawer-w)` (340-420px)
- **Animation target:** Translate 250px right, 200px up

### Mobile (<1024px)
- **Upsell cards:** 2 columns (`grid-cols-2`)
- **Cart drawer:** Full-screen overlay
- **Animation target:** Same (250px right works for centering effect)

---

## 💡 User Experience Notes

### Upsell Best Practices
✅ Show 2-3 relevant items (not overwhelming)  
✅ Clear, benefit-driven copy ("Pairs well with pasta")  
✅ One-click add (no modal friction)  
✅ Instant feedback (animation + toast)  
✅ Smart merging (no duplicate confusion)  

### Rewards Best Practices
✅ Show progress (gamification)  
✅ Encourage action ("25 more stars!")  
✅ Celebrate wins (confetti at milestone)  
✅ Clear value proposition ("free items")  
✅ Non-intrusive placement (between totals and checkout)  

---

## 🔄 State Management

### Upsell Component State
```typescript
const [recommendations, setRecommendations] = useState<Item[]>([]);
const [loading, setLoading] = useState(false);
const [addedItems, setAddedItems] = useState<Set<string>>(new Set());
```

### Stars Component State
```typescript
const [stars, setStars] = useState(0);           // Calculated value
const [displayStars, setDisplayStars] = useState(0); // Animated value
const [showConfetti, setShowConfetti] = useState(false);
```

### Cart Context (from useCart)
```typescript
items: CartItem[]          // All cart lines
totals: CartTotals         // Calculated totals
addItem: (item) => void    // Add/merge function
```

---

## 🎯 Conversion Metrics to Track

### Upsell Performance
- [ ] Click-through rate (CTR) on "Add" buttons
- [ ] Average upsell items added per order
- [ ] Revenue increase from upsells
- [ ] Most popular upsell items
- [ ] Position impact (first vs third card)

### Rewards Engagement
- [ ] % of users viewing rewards box
- [ ] % reaching milestone (500 stars)
- [ ] Average stars per order
- [ ] Correlation: stars shown → order completion
- [ ] % of users asking about redemption

---

## ⚙️ Configuration Quick Reference

```typescript
// Star calculation rate
const STARS_PER_DOLLAR = 10;

// Next reward threshold
const REWARD_THRESHOLD = 500;

// Animation timings
const FLY_ANIMATION_MS = 600;
const BUTTON_ADDED_DURATION_MS = 2000;
const TOAST_DURATION_MS = 2000;
const COUNT_UP_DURATION_MS = 500;
const CONFETTI_DURATION_MS = 1500;

// Recommendation count
const MAX_RECOMMENDATIONS = 3;

// Mock API delay
const API_DELAY_MS = 800;
```

---

## 🚀 Quick Test Script

```
1. Add item to cart → Cart drawer opens
2. Scroll to "You'll love these too ❤️"
3. Click "Add" on Garlic Bread
   ✓ Button turns green "Added ✓"
   ✓ Toast appears top-right
   ✓ Image flies and disappears
   ✓ Cart count increases
   ✓ Subtotal updates
4. Scroll to Stars Reward Box
   ✓ Number counts up
   ✓ Progress bar fills
   ✓ Message updates
5. Add enough items to hit 500 stars
   ✓ Confetti explodes
   ✓ Message: "Reward unlocked!"
6. Click same upsell again
   ✓ Quantity increases (no duplicate)
7. Remove items
   ✓ Stars decrease
   ✓ Progress bar shrinks
```

---

## 📦 Component Exports

```typescript
// AIMenuRecommendations.tsx
export const AIMenuRecommendations: React.FC<AIMenuRecommendationsProps>

// StarsRewardBox.tsx
export const StarsRewardBox: React.FC<StarsRewardBoxProps>
```

### Usage Example
```tsx
import { AIMenuRecommendations } from './components/cart/AIMenuRecommendations';
import { StarsRewardBox } from './components/cart/StarsRewardBox';

// In CheckoutStepReview
<AIMenuRecommendations
  cartItems={items.map(i => ({ itemId: i.sku, qty: i.qty }))}
  brandColor={brandColor}
  onAdd={handleRecommendationAdd}
/>

<StarsRewardBox
  subtotalCents={totals.subtotal}
  brandColor={brandColor}
/>
```

---

## 🎨 Design Tokens

```css
/* Spacing */
--upsell-card-padding: 0.75rem (p-3)
--upsell-grid-gap: 0.75rem (gap-3)
--stars-box-padding: 1rem (p-4)

/* Border Radius */
--upsell-card-radius: 0.75rem (rounded-xl)
--button-radius: 0.5rem (rounded-lg)
--stars-box-radius: 0.75rem (rounded-xl)

/* Typography */
--upsell-header-size: 1rem (text-base)
--upsell-item-name-size: 0.75rem (text-xs)
--stars-count-size: 1.25rem (text-xl)
--stars-message-size: 0.75rem (text-xs)

/* Shadows */
--card-hover-shadow: 0 4px 6px -1px rgba(0,0,0,0.1)
--fly-image-shadow: 0 4px 20px rgba(0,0,0,0.2)
--checkout-footer-shadow: 0 -2px 10px rgba(0,0,0,0.1)
```

---

This visual guide provides all specifications needed to understand, customize, or replicate the upsell and rewards features!
