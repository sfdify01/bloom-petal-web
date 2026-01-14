# Cart Rewards - Visual Examples

## Overview

Visual reference for all CartRewards component states and variations.

## State Matrix

| User Status | Cart Total | Current Stars | Stars to Earn | Projected | Eligible? | Display |
|------------|-----------|---------------|---------------|-----------|-----------|---------|
| Guest | $0 | - | 0 | 0 | No | Neutral gray card |
| Guest | $25 | - | 250 | 250 | No | Amber card, signup CTA |
| Guest | $60 | - | 600 | 600 | Yes | Amber card + green banner |
| Logged In | $0 | 300 | 0 | 300 | No | Neutral gray card |
| Logged In | $15 | 450 | 150 | 600 | Yes | Amber card + green banner |
| Logged In | $38 | 120 | 380 | 500 | Yes | Amber card + green banner (exact) |
| Logged In | $20 | 700 | 200 | 900 | Yes | Amber card + green banner (over) |

## Visual States

### State 1: Empty Cart (Any User)

```
┌───────────────────────────────────────┐
│                                        │
│  ⭐  Add items to see your stars      │
│                                        │
└───────────────────────────────────────┘
```

**Styling:**
- Gray border (`border-gray-200`)
- Gray background (`bg-gray-50`)
- Gray text (`text-gray-500`)
- Simple, minimal design

---

### State 2: Guest with Items (Not Eligible)

```
┌───────────────────────────────────────┐
│ ⭐ You'll earn 250 Stars!        ✨   │
│ Create an account to track your       │
│ rewards and redeem perks.             │
│                                        │
│ Progress to next reward                │
│ ██████████░░░░░░░░░░ 250 / 500 ⭐    │
│ Earn 250 more stars for a free        │
│ treat 🎁                              │
│                                        │
│ ┌─────────────────────┐               │
│ │ ⭐ Log in / Create   │               │
│ │    account           │               │
│ └─────────────────────┘               │
│ [What is Loyalty?]                    │
│                                        │
│ Sign up to start earning stars on     │
│ every order. 100% free to join!       │
└───────────────────────────────────────┘
```

**Styling:**
- Amber border (`border-2 border-amber-200`)
- Gradient background (`from-amber-50 to-orange-50`)
- Amber text (`text-amber-900`)
- Star icon (filled, amber-400)
- Sparkle decoration (top-right, opacity-20)
- Progress bar: amber-100 background, amber-400→orange-400 gradient fill
- Brand-colored button
- Underlined link for secondary action

---

### State 3: Guest with Items (Will Be Eligible)

```
┌───────────────────────────────────────┐
│ ⭐ You'll earn 680 Stars!        ✨   │
│ Create an account to track your       │
│ rewards and redeem perks.             │
│                                        │
│ Progress to next reward                │
│ ████████████████████ 500 / 500 ⭐    │
│ 🎉 Reward unlocked! You can redeem.   │
│                                        │
│ ┌─────────────────────────────────┐   │
│ │ ✅ Reward unlocked!             │   │
│ │ Visit Loyalty to redeem your    │   │
│ │ free item.                       │   │
│ └─────────────────────────────────┘   │
│                                        │
│ ┌─────────────────────┐               │
│ │ ⭐ Log in / Create   │               │
│ │    account           │               │
│ └─────────────────────┘               │
│ [What is Loyalty?]                    │
│                                        │
│ You'll qualify for a free item once   │
│ you create an account.                │
└───────────────────────────────────────┘
```

**Styling:**
- Same amber theme as State 2
- Green success banner:
  - Background: `bg-emerald-50`
  - Border: `border-2 border-emerald-200`
  - Text: `text-emerald-800`
  - Icon: CheckCircle in `text-emerald-600`

---

### State 4: Logged In (Not Close to Threshold)

```
┌───────────────────────────────────────┐
│ 🎁 You'll earn 200 Stars!        ✨   │
│ Current balance: 150 ⭐               │
│                                        │
│ Progress to next reward                │
│ ███████░░░░░░░░░░░░░ 350 / 500 ⭐    │
│ Earn 150 more for a free treat 🎁     │
│                                        │
│ ┌─────────────────────┐               │
│ │ 🎁 View Loyalty      │               │
│ └─────────────────────┘               │
│                                        │
│ Stars never expire. Redeem anytime    │
│ for free items and exclusive perks.   │
└───────────────────────────────────────┘
```

**Styling:**
- Amber theme
- Gift icon instead of star (logged-in indicator)
- Current balance shown prominently
- Progress at 70% (350/500)
- Single CTA button

---

### State 5: Logged In (Almost There!)

```
┌───────────────────────────────────────┐
│ 🎁 You'll earn 50 Stars!         ✨   │
│ Current balance: 450 ⭐               │
│                                        │
│ Progress to next reward                │
│ ████████████████████ 500 / 500 ⭐    │
│ You're almost there! 0 more stars ⭐   │
│                                        │
│ ┌─────────────────────┐               │
│ │ 🎁 View Loyalty      │               │
│ └─────────────────────┘               │
│                                        │
│ Stars never expire. Redeem anytime    │
│ for free items and exclusive perks.   │
└───────────────────────────────────────┘
```

**Styling:**
- Progress bar at 100% (exactly 500)
- Special message: "You're almost there! 0 more stars ⭐"
- Motivational, excitement building

---

### State 6: Logged In (Eligible!)

```
┌───────────────────────────────────────┐
│ 🎁 You'll earn 200 Stars!        ✨   │
│ Current balance: 600 ⭐               │
│                                        │
│ Progress to next reward                │
│ ████████████████████ 800 / 500 ⭐    │
│ 🎉 Reward unlocked! You can redeem.   │
│                                        │
│ ┌─────────────────────────────────┐   │
│ │ ✅ Reward unlocked!             │   │
│ │ Visit Loyalty to redeem your    │   │
│ │ free item.                       │   │
│ └─────────────────────────────────┘   │
│                                        │
│ ┌─────────────────────┐               │
│ │ 🎁 View Loyalty      │               │
│ └─────────────────────┘               │
│                                        │
│ Stars never expire. Redeem anytime    │
│ for free items and exclusive perks.   │
└───────────────────────────────────────┘
```

**Styling:**
- Green success banner (same as State 3)
- Progress shows 800 (projected) but display shows "800 / 500"
- Progress bar capped at 100%
- Celebration message

---

## Component Anatomy

### Header Section
```
┌─────────────────────────────────────────┐
│ [Icon] You'll earn XXX Stars!      [✨] │
│ [Status Line]                           │
└─────────────────────────────────────────┘
```

**Elements:**
- **Icon**: Star (⭐) for guest, Gift (🎁) for logged-in
- **Headline**: Dynamic star count (animates on change)
- **Sparkle**: Decorative element (top-right)
- **Status**: "Current balance" or "Create account" message

### Progress Section
```
┌─────────────────────────────────────────┐
│ Progress to next reward                 │
│ ████████████░░░░░░░░ XXX / 500 ⭐      │
│ [Encouragement message]                 │
└─────────────────────────────────────────┘
```

**Elements:**
- **Label**: "Progress to next reward"
- **Stars Display**: "450 / 500 ⭐" format
- **Progress Bar**: Animated fill with gradient
- **Message**: Context-aware encouragement

### Success Banner (When Eligible)
```
┌─────────────────────────────────────────┐
│ ✅ Reward unlocked!                     │
│ Visit Loyalty to redeem your free item. │
└─────────────────────────────────────────┘
```

**Elements:**
- CheckCircle icon
- Bold headline
- Action-oriented copy
- Emerald color scheme

### CTA Section
```
┌─────────────────────────────────────────┐
│ [Primary Button] [Secondary Link]       │
└─────────────────────────────────────────┘
```

**Guest CTAs:**
- Primary: "⭐ Log in / Create account" (button)
- Secondary: "What is Loyalty?" (link)

**Logged-In CTA:**
- Primary: "🎁 View Loyalty" (button)

### Footer
```
┌─────────────────────────────────────────┐
│ [Informational copy in small italic]    │
└─────────────────────────────────────────┘
```

**Messages:**
- Guest: "Sign up to start earning stars on every order. 100% free to join!"
- Logged-in: "Stars never expire. Redeem anytime for free items and exclusive perks."

---

## Color Palette

### Amber Theme (Main Card)
- Background: `from-amber-50 to-orange-50`
- Border: `border-amber-200`
- Primary Text: `text-amber-900`
- Secondary Text: `text-amber-900/80`
- Accent: `text-amber-600`
- Progress Background: `bg-amber-100`
- Progress Fill: `from-amber-400 to-orange-400`

### Emerald Theme (Success)
- Background: `bg-emerald-50`
- Border: `border-emerald-200`
- Primary Text: `text-emerald-800`
- Secondary Text: `text-emerald-700`
- Icon: `text-emerald-600`

### Gray Theme (Empty State)
- Background: `bg-gray-50`
- Border: `border-gray-200`
- Text: `text-gray-500`

### Brand Color (CTAs)
- Button Background: `brandColor` prop (default: #B64D2E)
- Button Text: `text-white`
- Hover: `opacity-90`

---

## Animation Sequence

### On Mount
1. Component fades in (opacity 0 → 1)
2. Slides up slightly (y: 10 → 0)
3. Duration: 300ms

### On Value Change
1. Number scales (1.05 → 1.0)
2. Progress bar animates to new width
3. Duration: 500ms

### Success Banner
1. Fades in (opacity 0 → 1)
2. Scales up (0.95 → 1.0)
3. Duration: 300ms

---

## Responsive Behavior

### Desktop (1024px+)
- Max width: 400px (contained in cart sidebar)
- Full feature set visible
- Side-by-side CTAs

### Tablet (768px - 1023px)
- Full width within cart
- Stacked CTAs
- Same visual treatment

### Mobile (<768px)
- Full width
- Touch-optimized buttons (44px height)
- Reduced padding on edges
- All features preserved

---

## Accessibility Features

### Semantic Structure
```html
<div role="status" aria-live="polite">
  <div><!-- Header --></div>
  <div><!-- Progress --></div>
  <div><!-- Success Banner --></div>
  <div><!-- CTAs --></div>
  <div><!-- Footer --></div>
</div>
```

### Screen Reader Support
- Progress labeled: "Progress to next reward: 450 out of 500 stars"
- Success banner announced when it appears
- Button labels descriptive ("View Loyalty page")
- Star symbols have text alternatives

### Keyboard Navigation
- All CTAs are keyboard accessible (Tab order)
- Focus indicators visible
- Enter/Space activate buttons

### Color Contrast
- All text meets WCAG AA standards
- Amber on amber-50: 7.2:1 ratio
- Emerald on emerald-50: 6.8:1 ratio
- White on brand color: 4.8:1 ratio

---

## Edge Cases Handled

### Zero Cart
- Shows neutral gray card
- No progress or CTAs
- Simple message: "Add items to see your stars"

### Exact Threshold
- Progress bar shows 100%
- Display shows "500 / 500"
- Success banner appears
- Celebration message

### Over Threshold
- Progress bar capped at 100%
- Display shows actual (e.g., "800 / 500")
- Success banner visible
- No confusion about "extra" progress

### No Threshold Configured
- Progress section hidden
- Only shows stars to earn
- No eligibility checking

### Loyalty Disabled
- Component doesn't render at all
- No visual artifact or empty space

---

## Testing States

To test all states locally:

1. **Empty Cart**: Clear cart, view component
2. **Guest Small Order**: $25 cart, not logged in
3. **Guest Large Order**: $60 cart, not logged in (eligible)
4. **Logged In Low**: Sign in with 100 stars, $15 order
5. **Logged In Close**: 450 stars, $5 order (hits 500 exactly)
6. **Logged In Eligible**: 600 stars, any order (already over threshold)

---

## Quick Copy Reference

### Headlines
- Guest: "You'll earn XXX Stars!"
- Logged-in: "You'll earn XXX Stars!"

### Sub-Headlines
- Guest: "Create an account to track your rewards and redeem perks."
- Logged-in: "Current balance: XXX ⭐"

### Progress Labels
- "Progress to next reward"
- "XXX / 500 ⭐"

### Encouragement Messages
- Far from threshold: "Earn XXX more for a free treat 🎁"
- Close (≤100 needed): "You're almost there! XXX more stars ⭐"
- Eligible: "🎉 Reward unlocked! You can redeem."

### Success Banner
- "Reward unlocked!"
- "Visit Loyalty to redeem your free item."

### CTAs
- Guest Primary: "⭐ Log in / Create account"
- Guest Secondary: "What is Loyalty?"
- Logged-in: "🎁 View Loyalty"

### Footer
- Guest: "Sign up to start earning stars on every order. 100% free to join!"
- Logged-in: "Stars never expire. Redeem anytime for free items and exclusive perks."

---

**Remember:** The component adapts automatically based on props. You only need to pass the right data and it handles all visual states! 🎨
