# Cart Rewards - Quick Start Guide

## 🎯 What It Does

Shows customers their loyalty rewards progress directly in the cart, encouraging account creation and order completion.

## 🚀 Quick Setup

### 1. Enable in Config

Edit `/data/sample/config.json`:

```json
{
  "loyalty": {
    "enabled": true,
    "earnPerDollar": 10,
    "rewardThreshold": 500,
    "loyaltyHref": "/loyalty"
  }
}
```

### 2. It Just Works!

The system automatically:
- ✅ Detects if user is logged in
- ✅ Fetches their current stars balance
- ✅ Calculates stars from cart total
- ✅ Shows progress and eligibility
- ✅ Updates in real-time

## 📱 What Users See

### Guest Users (Not Logged In)

```
┌─────────────────────────────────────────┐
│ ⭐ You'll earn 380 Stars!               │
│                                          │
│ Create an account to track your         │
│ rewards and redeem perks.                │
│                                          │
│ Progress to next reward                  │
│ ████████████░░░░ 380 / 500 ⭐           │
│ Earn 120 more stars for a free treat 🎁 │
│                                          │
│ [Log in / Create account]                │
│ [What is Loyalty?]                       │
│                                          │
│ Sign up to start earning stars on        │
│ every order. 100% free to join!          │
└─────────────────────────────────────────┘
```

**Goal:** Encourage signup by showing potential rewards

### Logged-In Users (Not Eligible Yet)

```
┌─────────────────────────────────────────┐
│ 🎁 You'll earn 200 Stars!               │
│ Current balance: 250 ⭐                  │
│                                          │
│ Progress to next reward                  │
│ █████████████████░ 450 / 500 ⭐         │
│ You're almost there! 50 more stars       │
│                                          │
│ [View Loyalty]                           │
│                                          │
│ Stars never expire. Redeem anytime.      │
└─────────────────────────────────────────┘
```

**Goal:** Show progress to motivate completion

### Logged-In Users (Eligible!)

```
┌─────────────────────────────────────────┐
│ 🎁 You'll earn 200 Stars!               │
│ Current balance: 600 ⭐                  │
│                                          │
│ Progress to next reward                  │
│ ████████████████████ 800 / 500 ⭐       │
│ 🎉 Reward unlocked! You can redeem.     │
│                                          │
│ ┌─────────────────────────────────────┐ │
│ │ ✅ Reward unlocked!                 │ │
│ │ Visit Loyalty to redeem your free   │ │
│ │ item.                                │ │
│ └─────────────────────────────────────┘ │
│                                          │
│ [View Loyalty]                           │
└─────────────────────────────────────────┘
```

**Goal:** Celebrate achievement and drive redemption

## 🎨 Visual Features

### Design Elements
- **Amber gradient background** - Warm, inviting
- **Star icons** - Recognizable loyalty symbol
- **Progress bar** - Visual feedback with shine animation
- **Green success banner** - Celebration when eligible
- **Sparkle decoration** - Subtle visual interest

### Animations
- Fade in on mount (300ms)
- Number updates pulse slightly
- Progress bar fills smoothly
- Success banner scales in

## 💡 How It Calculates

### Stars Earned
```typescript
starsToEarn = Math.round((subtotalCents / 100) * earnPerDollar)

// Example: $38.00 order, 10 stars per dollar
// = (3800 / 100) * 10
// = 38 * 10
// = 380 stars
```

### Projected Balance
```typescript
projectedStars = currentStars + starsToEarn

// Example: User has 250 stars, earning 200 more
// = 250 + 200
// = 450 stars projected
```

### Eligibility Check
```typescript
isEligible = projectedStars >= rewardThreshold

// Example: 450 stars, threshold is 500
// = 450 >= 500
// = false (not yet eligible)

// Example: 600 stars, threshold is 500
// = 600 >= 500
// = true (eligible! 🎉)
```

## 🔧 Customization

### Change Earn Rate
Want to give 5 stars per dollar instead of 10?

```json
{
  "loyalty": {
    "earnPerDollar": 5
  }
}
```

### Change Reward Threshold
Want rewards at 1,000 stars instead of 500?

```json
{
  "loyalty": {
    "rewardThreshold": 1000
  }
}
```

### Change Loyalty Page URL
Custom loyalty page location?

```json
{
  "loyalty": {
    "loyaltyHref": "/rewards"
  }
}
```

### Disable Entirely
Turn off loyalty features?

```json
{
  "loyalty": {
    "enabled": false
  }
}
```

## 📊 Example Scenarios

### Scenario 1: Small Order
- Cart: $12.00
- Earn: 120 stars
- Guest sees: "You'll earn 120 ⭐"
- Logged-in (current 400): "450 / 500 - Almost there! 50 more"

### Scenario 2: Large Order
- Cart: $68.00
- Earn: 680 stars
- Guest sees: "You'll earn 680 ⭐" + success banner (exceeds threshold)
- Logged-in (current 100): "780 / 500 - Reward unlocked! 🎉"

### Scenario 3: Just Over Threshold
- Cart: $52.00
- Earn: 520 stars
- Logged-in (current 0): "520 / 500 - Reward unlocked!"
- Progress bar at 100%, green success banner

### Scenario 4: Already Eligible
- Cart: $20.00
- Earn: 200 stars
- Logged-in (current 600): "800 / 500" - still shows success banner
- Encourages redemption of existing rewards

## 🎯 Key Messages

### For Guests
- **Value Proposition:** "Create an account to track your rewards"
- **Incentive:** Shows exact stars they'll earn
- **Urgency:** None - friendly encouragement
- **CTA:** "Log in / Create account" (primary action)

### For Logged-In Users
- **Recognition:** "Current balance: 250 ⭐"
- **Progress:** Visual bar showing journey
- **Motivation:** "You're almost there!"
- **CTA:** "View Loyalty" (explore rewards)

### When Eligible
- **Celebration:** "Reward unlocked! 🎉"
- **Action:** "Visit Loyalty to redeem"
- **Urgency:** Immediate gratification available
- **CTA:** "View Loyalty" (redeem now)

## 🐛 Troubleshooting

### Component Not Showing?
Check: `loyalty.enabled = true` in config

### Shows 0 Stars for Logged-In User?
Check: Auth context is providing `loyaltyBalance`

### Progress Bar Not Updating?
Cart subtotal should trigger recalculation automatically

### Wrong Calculations?
Verify `earnPerDollar` setting (should be 10 by default)

### Navigation Not Working?
Verify `onNavigate` prop is passed from parent

## 📱 Mobile Responsiveness

- Full width on mobile (no overflow)
- Touch-friendly buttons (44px minimum)
- Readable text sizes (14px+)
- Adequate spacing between elements
- Progress bar visible and interactive

## ♿ Accessibility

- Semantic HTML structure
- Color contrast meets WCAG AA
- Interactive elements keyboard accessible
- Progress labeled with screen-reader text
- Icons have descriptive meaning

## 🚀 Next Steps

1. **Test the guest flow** - Clear cookies, add items, see rewards preview
2. **Test the logged-in flow** - Sign in, add items, watch balance update
3. **Cross threshold** - Add enough items to hit 500 stars, see celebration
4. **Customize config** - Adjust earn rate and threshold for your business
5. **Monitor engagement** - Track signup rate from cart rewards prompt

## 📚 Related Docs

- [CART_REWARDS_SYSTEM.md](./CART_REWARDS_SYSTEM.md) - Full technical documentation
- [AUTH_ACCOUNT_SYSTEM.md](./AUTH_ACCOUNT_SYSTEM.md) - User authentication
- [CART_SYSTEM.md](./CART_SYSTEM.md) - Cart state management

---

**Questions?** The CartRewards component is designed to be plug-and-play. Just ensure loyalty is enabled in your config and it will automatically adapt to your users' authentication status! 🎉
