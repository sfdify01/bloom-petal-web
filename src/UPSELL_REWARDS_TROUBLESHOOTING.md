# Upsell + Rewards Troubleshooting Guide

## Common Issues & Solutions

---

## 🔴 Upsell Issues

### Issue 1: "Add" button doesn't do anything
**Symptoms:**
- Click on "Add" button
- No toast appears
- Cart doesn't update

**Possible Causes:**
1. `onAdd` handler not connected properly
2. `useCart` hook not available in parent
3. Console errors blocking execution

**Solution:**
```typescript
// In SmartCart.tsx, verify:
const { items, clearCart, updateItemQty, removeItem, addItem } = useCart();
//                                                      ^^^^^^^ Must be destructured

// In CheckoutStepReview.tsx, verify:
<AIMenuRecommendations
  cartItems={items.map(item => ({ itemId: item.sku, qty: item.qty }))}
  brandColor={brandColor}
  onAdd={handleRecommendationAdd} // ← Must pass handler
/>

// In SmartCart.tsx, verify handler exists:
const handleRecommendationAdd = (item: any) => {
  const cartItem = {
    sku: item.id,
    name: item.name,
    price: Math.round(item.price * 100),
    qty: 1,
    image: item.imageUrl,
    mods: [],
    note: '',
  };
  addItem(cartItem); // ← Must call addItem
};
```

---

### Issue 2: Fly animation doesn't show
**Symptoms:**
- Item adds to cart
- Toast shows
- But no flying image

**Possible Causes:**
1. `.upsell-card` class missing on parent div
2. Image not found in DOM
3. Animation too fast to see

**Solution:**
```tsx
// Verify card has class:
<motion.div className="upsell-card rounded-xl ...">
  <div className="aspect-square ...">
    <ImageWithFallback src={item.imageUrl} alt={item.name} />
    {/*                 ^^^^^^^^^^^^^^^^^ Image must load */}
  </div>
  <button onClick={(e) => handleAdd(item, e.currentTarget)}>
    {/*                               ^^^^^^^^^^^^^^^ Must pass button ref */}
    Add
  </button>
</motion.div>

// Check browser console for errors:
// DevTools → Console → Look for DOM errors
```

**Debug Animation:**
```typescript
// In AIMenuRecommendations.tsx, add console.log:
const animateToCart = (button: HTMLButtonElement) => {
  const card = button.closest('.upsell-card');
  const imgElement = card?.querySelector('img');
  
  console.log('Card found:', card);
  console.log('Image found:', imgElement);
  
  if (!imgElement) {
    console.error('No image found for animation!');
    return;
  }
  // ... rest of animation
};
```

---

### Issue 3: Items duplicate instead of merging
**Symptoms:**
- Add "Garlic Bread" 
- Add "Garlic Bread" again
- Cart shows 2 separate lines instead of qty: 2

**Possible Causes:**
1. `_key` generation inconsistent
2. Mods or notes differ
3. Old cart data in localStorage

**Solution:**
```typescript
// In useCart.ts, verify generateLineKey:
function generateLineKey(item: Omit<CartItem, 'id' | '_key'>): string {
  const sortedMods = [...(item.mods || [])]
    .map(m => ({ id: m.id, name: m.name, price: m.price || 0 }))
    .sort((a, b) => a.id.localeCompare(b.id)); // ← Must sort
  
  const note = (item.note || '').trim(); // ← Must normalize
  
  return JSON.stringify({
    sku: item.sku,
    mods: sortedMods,
    note,
  });
}

// Verify recommendations have no mods/notes:
const cartItem = {
  sku: item.id,
  name: item.name,
  price: Math.round(item.price * 100),
  qty: 1,
  image: item.imageUrl,
  mods: [],        // ← Empty array
  note: '',        // ← Empty string
};
```

**Clear localStorage if needed:**
```javascript
// In browser console:
localStorage.removeItem('tabsy-cart');
// Then refresh page
```

---

### Issue 4: Recommendations don't show
**Symptoms:**
- Cart has items
- Scroll to recommendations area
- Section is blank/missing

**Possible Causes:**
1. `cartItems` empty or wrong format
2. Mock delay too long
3. Component hidden by CSS

**Solution:**
```tsx
// Verify cartItems prop format:
<AIMenuRecommendations
  cartItems={items.map(item => ({ 
    itemId: item.sku,  // ← Must be 'itemId'
    qty: item.qty      // ← Must be 'qty'
  }))}
  // ...
/>

// Check component render condition:
if (cartItems.length === 0 || recommendations.length === 0) return null;
//                            ^^^^^^^^^^^^^^^^^^^^^^^^^ Must have data

// Reduce mock delay for testing:
await new Promise(resolve => setTimeout(resolve, 100)); // Was 800
```

---

## ⭐ Star Rewards Issues

### Issue 5: Stars don't show
**Symptoms:**
- Cart has items
- Scroll down
- No star rewards box

**Possible Causes:**
1. `subtotalCents` is 0
2. Component not imported
3. Render condition failing

**Solution:**
```tsx
// In CheckoutStepReview.tsx, verify import:
import { StarsRewardBox } from './StarsRewardBox';

// Verify placement (after Order Summary):
<div className="bg-gray-50 rounded-xl p-4 space-y-2">
  {/* Order summary content */}
</div>

{/* Stars Reward Box */}
<StarsRewardBox 
  subtotalCents={totals.subtotal} // ← Must be in CENTS
  brandColor={brandColor}
/>

// Check render condition in StarsRewardBox.tsx:
if (subtotalCents === 0) return null; // ← Won't show if $0
```

**Verify subtotal calculation:**
```typescript
// In SmartCart.tsx:
const subtotalCents = items.reduce((sum, item) => 
  sum + item.price * item.qty, 0
); // ← price should already be in cents

console.log('Subtotal cents:', subtotalCents); // Debug
```

---

### Issue 6: Star count doesn't animate
**Symptoms:**
- Stars show
- Number appears instantly
- No count-up effect

**Possible Causes:**
1. Effect dependencies missing
2. Initial render sets both states
3. Duration too fast

**Solution:**
```typescript
// In StarsRewardBox.tsx, verify useEffect:
useEffect(() => {
  if (calculatedStars === stars) return; // ← Skip if no change
  
  setStars(calculatedStars);
  
  const duration = 500; // ← Adjust timing
  const steps = 20;
  const increment = (calculatedStars - displayStars) / steps;
  let currentStep = 0;
  
  const timer = setInterval(() => {
    currentStep++;
    if (currentStep >= steps) {
      setDisplayStars(calculatedStars); // ← Final value
      clearInterval(timer);
    } else {
      setDisplayStars(prev => Math.round(prev + increment));
    }
  }, duration / steps);
  
  return () => clearInterval(timer); // ← Cleanup
}, [calculatedStars, stars, displayStars]);
```

---

### Issue 7: Progress bar doesn't fill
**Symptoms:**
- Star count shows
- Progress bar is empty
- Percentage shows 0%

**Possible Causes:**
1. CSS not applied
2. Width calculation wrong
3. Motion not animating

**Solution:**
```tsx
// Verify motion.div:
<motion.div
  initial={{ width: 0 }}
  animate={{ width: `${progressPercent}%` }} // ← Must include %
  transition={{ duration: 0.5, ease: 'easeOut' }}
  className="h-full bg-gradient-to-r from-amber-400 to-orange-400"
>
```

**Check calculation:**
```typescript
const progressPercent = Math.min(100, (calculatedStars / nextRewardThreshold) * 100);
//                      ^^^^^^^^ Cap at 100%

console.log('Progress:', progressPercent, '%'); // Debug
```

---

### Issue 8: Confetti doesn't appear
**Symptoms:**
- Hit 500 stars
- No confetti burst
- Message updates correctly

**Possible Causes:**
1. Threshold detection not working
2. Confetti z-index too low
3. Parent overflow: hidden

**Solution:**
```typescript
// Verify threshold detection:
useEffect(() => {
  if (calculatedStars === stars) return;
  
  const wasAboveThreshold = stars >= nextRewardThreshold;
  const isNowAboveThreshold = calculatedStars >= nextRewardThreshold;
  
  console.log('Was above:', wasAboveThreshold); // Debug
  console.log('Now above:', isNowAboveThreshold); // Debug
  
  if (!wasAboveThreshold && isNowAboveThreshold) {
    console.log('🎉 CONFETTI!'); // Should log
    setShowConfetti(true);
    setTimeout(() => setShowConfetti(false), 3000);
  }
  // ...
}, [calculatedStars, stars, displayStars, nextRewardThreshold]);
```

**Check parent container:**
```tsx
// Parent must NOT have overflow-hidden:
<motion.div className="relative overflow-hidden ..."> 
  {/*                    ^^^^^^^^^^^^^^^^ This will clip confetti */}
  
// Change to:
<motion.div className="relative ...">
  {/* Confetti can escape now */}
</motion.div>
```

---

## 🐛 General Debugging

### Check Cart Context Available
```tsx
// In any component using cart:
const { items, addItem } = useCart();

useEffect(() => {
  console.log('Cart items:', items);
  console.log('AddItem function:', addItem);
}, [items, addItem]);
```

### Check Toast System Working
```tsx
import { toast } from 'sonner@2.0.3';

// Test toast:
toast.success('Test message');
toast.error('Error message');
toast.info('Info message');
```

### Check Motion/React Installed
```bash
# In project root:
npm list motion
npm list react
npm list lucide-react
```

### Browser DevTools Checks
```
1. Console → Check for errors
2. Network → Verify unsplash images load
3. Elements → Inspect .upsell-card, .stars-reward-box
4. Performance → Check animation frame rate
```

---

## 🔧 Performance Issues

### Issue 9: Cart drawer slow to open
**Symptoms:**
- Click cart button
- Delay before drawer opens
- Laggy animation

**Possible Causes:**
1. Too many recommendations rendering
2. Large images not optimized
3. Re-renders on open

**Solution:**
```typescript
// Limit recommendations:
const mockRecs: RecommendedItem[] = [
  // Only 2-3 items, not 10+
];

// Optimize images:
imageUrl: 'https://source.unsplash.com/400x400/?item' 
//                                ^^^^^^^^ Size limit

// Use React.memo if needed:
export const AIMenuRecommendations = React.memo(({ ... }) => {
  // Component code
});
```

---

### Issue 10: Animations janky on mobile
**Symptoms:**
- Desktop smooth
- Mobile stutters
- Low FPS

**Possible Causes:**
1. Too many simultaneous animations
2. Box-shadow causing repaints
3. Non-GPU properties animating

**Solution:**
```typescript
// Use transform/opacity only (GPU-accelerated):
img.style.transform = 'translate(250px, -200px) scale(0) rotate(360deg)';
img.style.opacity = '0';
// Avoid animating: width, height, top, left, margin

// Reduce confetti particles on mobile:
{showConfetti && (
  [...Array(window.innerWidth < 768 ? 6 : 12)].map(...)
  //           ^^^^^^^^^^^^^^^^^^^^^^^ 6 on mobile, 12 on desktop
)}
```

---

## 📋 Pre-Launch Checklist

- [ ] Add item → Toast appears
- [ ] Add item → Cart count increases  
- [ ] Add item → Subtotal updates
- [ ] Add item → Stars increase
- [ ] Add same item → Quantity merges
- [ ] Upsell add → Fly animation plays
- [ ] Stars count → Animates up/down
- [ ] Hit 500 stars → Confetti bursts
- [ ] Progress bar → Fills correctly
- [ ] Mobile → All features work
- [ ] Desktop drawer → Scrolls properly
- [ ] Empty cart → No stars box
- [ ] No items → No recommendations
- [ ] Console → No errors
- [ ] Network → Images load

---

## 🆘 Emergency Fixes

### Quick disable upsells
```tsx
// In CheckoutStepReview.tsx, comment out:
{/* <AIMenuRecommendations ... /> */}
```

### Quick disable stars
```tsx
// In CheckoutStepReview.tsx, comment out:
{/* <StarsRewardBox ... /> */}
```

### Reset all cart data
```javascript
// Browser console:
localStorage.clear();
location.reload();
```

### Bypass animation (for testing)
```typescript
// In AIMenuRecommendations.tsx:
const animateToCart = (button: HTMLButtonElement) => {
  return; // ← Skip animation
  // ... animation code
};
```

---

## 📞 Support Resources

**Component Files:**
- `/components/cart/AIMenuRecommendations.tsx`
- `/components/cart/StarsRewardBox.tsx`  
- `/components/cart/CheckoutStepReview.tsx`
- `/components/cart/SmartCart.tsx`
- `/lib/cart/useCart.ts`

**Documentation:**
- `/UPSELL_REWARDS_SYSTEM.md` - Full implementation guide
- `/UPSELL_REWARDS_VISUAL_GUIDE.md` - Visual specifications
- This file - Troubleshooting

**External Dependencies:**
- `motion/react` - Animations
- `sonner@2.0.3` - Toast notifications
- `lucide-react` - Icons
- React context - Cart state

---

## 🧪 Test Data

```typescript
// Add test items to cart manually:
const testItems = [
  {
    sku: 'test-1',
    name: 'Test Pizza',
    price: 1599, // $15.99 in cents
    qty: 2,
    mods: [],
    note: ''
  },
  {
    sku: 'test-2', 
    name: 'Test Salad',
    price: 899, // $8.99
    qty: 1,
    mods: [],
    note: ''
  }
];

// Expected stars: floor((15.99*2 + 8.99) * 10) = 409 stars
// Expected progress: 409/500 = 81.8%
```

---

This troubleshooting guide should resolve 95% of issues. For anything else, check browser console first!
