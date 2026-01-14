# Cart Rewards System

## Overview

The Cart Rewards system displays an intelligent rewards panel in the cart (Step 1 of 3) that adapts based on authentication status and shows stars earned, progress toward rewards, and eligibility status.

## Features

### For Logged-In Users
- ✅ Shows **current stars balance** from loyalty profile
- ✅ Displays **stars to be earned** on current order (10 stars per $1)
- ✅ **Progress bar** showing journey to next reward threshold (configurable, default 500 stars)
- ✅ **Eligibility banner** when projected balance reaches reward threshold
- ✅ **"View Loyalty" CTA** to redeem rewards
- ✅ Real-time animated updates as cart changes

### For Guest Users
- ✅ Shows **stars they'll earn** if they create an account
- ✅ **Encouragement to sign up** with clear value proposition
- ✅ **"Log in / Create account" CTA** (redirects to /login?next=/menu)
- ✅ **"What is Loyalty?" link** to learn about the program
- ✅ Progress bar preview showing potential rewards

### Dynamic Behavior
- Calculates `starsToEarn = Math.round((subtotalCents / 100) * earnPerDollar)`
- Projects total: `projectedStars = currentStars + starsToEarn`
- Checks eligibility: `isEligible = projectedStars >= rewardThreshold`
- Updates in real-time as items are added/removed
- Smooth animations and visual feedback

## Configuration

### Site Config (`/data/sample/config.json`)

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

**Parameters:**
- `enabled` (boolean): Master toggle for loyalty features
- `earnPerDollar` (number): Stars earned per dollar spent (e.g., 10 = 10 stars per $1)
- `rewardThreshold` (number): Stars needed to unlock a free reward (e.g., 500)
- `loyaltyHref` (string): URL to loyalty/rewards page

## Components

### CartRewards (`/components/cart/CartRewards.tsx`)

Main rewards panel component that renders in the cart.

**Props:**
```typescript
interface CartRewardsProps {
  subtotalCents: number;        // Cart subtotal in cents
  earnPerDollar?: number;       // Stars per dollar (default: 10)
  rewardThreshold?: number;     // Stars for reward (default: 500)
  loyaltyHref?: string;         // Loyalty page URL (default: /loyalty)
  isLoggedIn: boolean;          // Auth status from context
  currentStars?: number;        // User's current balance (default: 0)
  brandColor?: string;          // Theme color (default: #B64D2E)
  onNavigate?: (path: string) => void; // Navigation handler
}
```

**Visual States:**

1. **Empty Cart** - Neutral gray card with "Add items to see your stars"
2. **Guest with Items** - Amber gradient with star icon, signup CTA, progress preview
3. **Logged In** - Amber gradient with gift icon, balance display, progress bar
4. **Eligible for Reward** - Green success banner with checkmark icon

### Helper Functions (`/lib/loyalty/client.ts`)

```typescript
// Calculate stars earned from order amount
export function calcStars(amountCents: number, earnPerDollar: number = 10): number {
  return Math.max(0, Math.round((amountCents / 100) * earnPerDollar));
}

// Get loyalty profile (would call /api/me or /api/loyalty/profile in production)
export async function getLoyaltyProfile(): Promise<{ stars: number } | null> {
  // Implementation...
}
```

## Integration

### CheckoutStepReview

The CartRewards component is integrated into the cart review step:

```tsx
{loyaltyConfig?.enabled && (
  <CartRewards
    subtotalCents={totals.subtotal}
    earnPerDollar={loyaltyConfig.earnPerDollar}
    rewardThreshold={loyaltyConfig.rewardThreshold}
    loyaltyHref={loyaltyConfig.loyaltyHref}
    isLoggedIn={!!user}
    currentStars={loyaltyBalance}
    brandColor={brandColor}
    onNavigate={onNavigate}
  />
)}
```

### Auth Context

Uses `useAuth()` hook to get:
- `user` - Current user object (null if not logged in)
- `loyaltyBalance` - User's current stars balance

## User Flows

### Guest Flow
1. User adds items to cart ($38.00)
2. CartRewards shows "You'll earn 380 Stars!"
3. Progress bar: "Earn 120 more stars for a free treat 🎁"
4. User clicks "Log in / Create account"
5. Redirected to /login?next=/menu
6. After login, returns to menu with authenticated state

### Logged-In Flow (Not Eligible)
1. User has 250 stars, adds $20 order
2. CartRewards shows:
   - "You'll earn 200 Stars!"
   - "Current balance: 250 ⭐"
   - Progress: 450 / 500 stars (90%)
   - "You're almost there! 50 more stars to unlock a reward."
3. User adds $5 more → progress updates to 500/500 (100%)
4. Green eligibility banner appears

### Logged-In Flow (Eligible)
1. User has 600 stars (already eligible)
2. CartRewards shows:
   - "You'll earn 200 Stars!" (on current order)
   - "Current balance: 600 ⭐"
   - Progress: 100% (800 projected)
   - ✅ Green banner: "Reward unlocked! Visit Loyalty to redeem your free item."
3. User clicks "View Loyalty" → navigates to /loyalty page

## Styling

### Design Tokens
- Border: `border-2 border-amber-200`
- Background: `bg-gradient-to-br from-amber-50 to-orange-50`
- Primary text: `text-amber-900`
- Secondary text: `text-amber-900/80`
- Accent: `text-amber-600`

### Progress Bar
- Container: `h-2.5 bg-amber-100`
- Fill: Gradient from amber-400 to orange-400
- Animated shine effect on progress
- Percentage label showing current/threshold

### Success Banner
- Background: `bg-emerald-50`
- Border: `border-2 border-emerald-200`
- Icon: CheckCircle in emerald-600
- Text: emerald-800/700

### Animations
- Component entry: Fade in + slide up (300ms)
- Number updates: Scale pulse (1.05 → 1.0)
- Progress bar: Animated fill with shine effect
- Success banner: Scale animation on appear

## Edge Cases

### Empty Cart
```tsx
if (subtotalCents === 0) {
  return (
    <div className="...gray-themed...">
      <Star /> Add items to see your stars
    </div>
  );
}
```

### Loyalty Disabled
```tsx
{loyaltyConfig?.enabled && <CartRewards {...props} />}
```
Component doesn't render if `loyalty.enabled = false` in config.

### No Threshold Set
```tsx
{rewardThreshold && (
  <div>Progress bar and encouragement message</div>
)}
```
Progress bar hidden if `rewardThreshold` is undefined/null.

### Order Exceeds Threshold
- Progress capped at 100%
- Shows `Math.min(projected, threshold)` in label
- Success banner always appears when eligible

## Copy Examples

### Guest Headlines
- "You'll earn 380 Stars!"
- "Create an account to track your rewards and redeem perks."
- "Sign up to start earning stars on every order. 100% free to join!"

### Logged-In Headlines
- "You'll earn 200 Stars!"
- "Current balance: 450 ⭐"
- "Stars never expire. Redeem anytime for free items and exclusive perks."

### Progress Messages
- `starsNeeded > 100`: "Earn 380 more stars for a free treat 🎁"
- `starsNeeded ≤ 100`: "You're almost there! 50 more stars to unlock a reward."
- `eligible`: "🎉 Reward unlocked! You can redeem a free item."

### Eligibility Banner
- "Reward unlocked!"
- "Visit Loyalty to redeem your free item."

## Testing Checklist

### Logged-In Path
- [x] Shows current stars balance from auth context
- [x] Displays stars to be earned on current order
- [x] Progress bar updates as items added/removed
- [x] Eligibility banner appears when threshold crossed
- [x] "View Loyalty" button navigates to loyalty page
- [x] Copy reflects authenticated state

### Guest Path
- [x] Shows stars they'll earn (no current balance)
- [x] Encouragement message to create account
- [x] "Log in / Create account" redirects to /login?next=/menu
- [x] "What is Loyalty?" link goes to loyalty page
- [x] Progress bar shows potential progress
- [x] Copy emphasizes signup value

### Threshold Behavior
- [x] Respects configurable `rewardThreshold` from config
- [x] Progress percentage calculated correctly
- [x] Eligibility banner appears only when eligible
- [x] Works with custom thresholds (100, 500, 1000, etc.)

### Edge Cases
- [x] Component hidden when loyalty.enabled = false
- [x] Empty cart shows neutral state
- [x] No threshold = no progress bar shown
- [x] Numbers format with thousands separators (1,250)
- [x] Mobile responsive (no overflow)

### Visual Quality
- [x] Brand color used for CTAs
- [x] Amber gradient background
- [x] Smooth animations on value changes
- [x] Icons positioned correctly
- [x] Readable contrast ratios (WCAG AA)
- [x] Decorative sparkle element

## Future Enhancements

### Potential Features
1. **Redemption in Cart** - Allow users to apply rewards directly during checkout
2. **Personalized Offers** - "Double stars on this order!" promotions
3. **Milestone Confetti** - Visual celebration when hitting exact threshold
4. **Streak Bonuses** - Bonus stars for consecutive orders
5. **Referral Integration** - Show referral bonus in cart if friend referred
6. **Custom Reward Tiers** - Multiple thresholds (500=free item, 1000=larger reward)
7. **Progress Animations** - More sophisticated progress bar animations
8. **Social Proof** - "Join 10,000+ members earning rewards"

### API Integration
Currently uses local state. For production:
- GET `/api/me` - Fetch user + loyalty balance
- GET `/api/loyalty/profile` - Dedicated loyalty endpoint
- POST `/api/loyalty/earn` - Credit stars after order placement
- POST `/api/loyalty/redeem` - Redeem rewards

## Related Documentation
- [AUTH_ACCOUNT_SYSTEM.md](./AUTH_ACCOUNT_SYSTEM.md) - Authentication context
- [CART_SYSTEM.md](./CART_SYSTEM.md) - Cart state management
- [LOYALTY_PROGRAM.md] - Full loyalty program documentation
- [STARS_REWARD_FIX.md](./STARS_REWARD_FIX.md) - Previous rewards implementation
