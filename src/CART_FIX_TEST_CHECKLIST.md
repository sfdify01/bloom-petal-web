# 🧪 Cart Overlap Fix - Testing Checklist

## Quick Test Guide

Use this checklist to verify the cart no longer overlaps the header.

---

## ✅ Mobile Tests

### Test 1: Cart Button & Drawer
1. Open the site on mobile or resize browser to mobile width (< 768px)
2. Navigate to `/menu`
3. Add an item to cart
4. Click the floating cart button (bottom right)
5. **Expected Result:**
   - ✅ Cart slides in from right
   - ✅ Cart starts BELOW the announcement bar (if visible)
   - ✅ Cart starts BELOW the navigation bar
   - ✅ Announcement bar remains fully visible
   - ✅ Navigation remains fully visible
   - ✅ You can see "Track", "Call", "Log in", "Order Now" buttons
   - ✅ Close X button is visible in cart

### Test 2: With Announcement Bar
1. Ensure announcement bar is showing ("New seasonal menu...")
2. Open cart
3. **Expected Result:**
   - ✅ Announcement bar visible at top
   - ✅ Navigation bar visible below announcement
   - ✅ Cart starts below both
   - ✅ No overlap at all

### Test 3: Without Announcement Bar
1. Close announcement bar (X button)
2. Open cart
3. **Expected Result:**
   - ✅ Navigation bar visible at top
   - ✅ Cart starts below navigation
   - ✅ Cart uses full height below nav

### Test 4: Navigation Functionality
1. Open cart
2. Try to click navigation items (while cart is open)
3. **Expected Result:**
   - ✅ Can click "Home", "Menu", "About" etc.
   - ✅ Navigation works while cart is open
   - ✅ Can access "Track Order"
   - ✅ Can access "Call"
   - ✅ Can access "Log in"

---

## ✅ Desktop Tests

### Test 5: Desktop Sidebar
1. Open the site on desktop (> 1024px width)
2. Navigate to `/menu`
3. Add items to cart
4. **Expected Result:**
   - ✅ Cart appears as fixed right sidebar
   - ✅ Sidebar starts BELOW announcement bar
   - ✅ Sidebar starts BELOW navigation
   - ✅ Sidebar height adjusts based on header height
   - ✅ No overlap with header

### Test 6: Scrolling Behavior
1. On desktop menu page with cart visible
2. Scroll down the page
3. **Expected Result:**
   - ✅ Header stays fixed at top
   - ✅ Cart sidebar stays fixed on right
   - ✅ Cart top edge aligns with bottom of header
   - ✅ No jumping or jittering

### Test 7: With/Without Announcement
1. Test with announcement bar visible
2. Close announcement bar
3. **Expected Result:**
   - ✅ Cart sidebar adjusts its top position smoothly
   - ✅ Moves up by ~40px when announcement closes
   - ✅ Always aligns with bottom of current header
   - ✅ Smooth transition (duration-250)

---

## ✅ Cross-Component Tests

### Test 8: CartSheet Component
1. If using CartSheet anywhere (standalone)
2. Open cart sheet
3. **Expected Result:**
   - ✅ Sheet uses z-40
   - ✅ Sheet appears below header
   - ✅ Overlay uses z-40
   - ✅ No overlap with navigation

### Test 9: ProductDrawer
1. Click on a menu item
2. Product drawer opens
3. **Expected Result:**
   - ✅ Drawer appears below header
   - ✅ Header remains accessible
   - ✅ Can close by clicking header items (if drawer allows)

### Test 10: CartRail
1. If CartRail is used (alternative cart)
2. Open cart
3. **Expected Result:**
   - ✅ Rail appears below header
   - ✅ Correct z-index (z-40)
   - ✅ No header overlap

---

## ✅ Z-Index Hierarchy Verification

### Test 11: Layer Stacking
1. Open cart on mobile
2. Press F12 to open DevTools
3. Inspect cart element
4. **Expected Values:**
   - Cart overlay: `z-index: 40` ✅
   - Cart content: `z-index: 40` ✅
   - Navigation: `z-index: 50` ✅
   - Announcement: `z-index: 50` ✅
   - Floating cart button: `z-index: 40` ✅

### Test 12: Compare with Dialogs
1. Open a menu item modal (Dialog component)
2. **Expected Result:**
   - ✅ Dialog uses z-50
   - ✅ Dialog appears ABOVE navigation (covers it)
   - ✅ This is correct for modal dialogs
   - ✅ Cart uses z-40 (below navigation)
   - ✅ This is correct for drawers/sheets

---

## ✅ Edge Cases

### Test 13: Small Screens
1. Test on very small mobile (iPhone SE, 375px width)
2. Open cart
3. **Expected Result:**
   - ✅ Cart doesn't break layout
   - ✅ Header still visible
   - ✅ Cart is scrollable if content overflows

### Test 14: Landscape Mobile
1. Rotate mobile device to landscape
2. Open cart
3. **Expected Result:**
   - ✅ Header visible
   - ✅ Cart appears correctly
   - ✅ No overlap issues

### Test 15: Tablet (iPad)
1. Test on tablet size (768px-1024px)
2. Open cart
3. **Expected Result:**
   - ✅ Cart behavior is correct
   - ✅ Header visible
   - ✅ Appropriate layout for screen size

### Test 16: Large Desktop
1. Test on large screen (> 1920px)
2. Open cart
3. **Expected Result:**
   - ✅ Cart sidebar positioned correctly
   - ✅ Doesn't overlap header
   - ✅ Maintains proper spacing

---

## ✅ Interaction Tests

### Test 17: Close Cart
1. Open cart
2. Click X button to close
3. **Expected Result:**
   - ✅ Cart closes smoothly
   - ✅ No flash of overlap during close animation
   - ✅ Header remains in correct position

### Test 18: Add Items with Cart Open
1. Open cart
2. Navigate back to menu (if cart allows)
3. Add another item
4. **Expected Result:**
   - ✅ Cart updates
   - ✅ No layout shifts
   - ✅ Header remains visible

### Test 19: Checkout Flow
1. Open cart
2. Proceed through checkout steps
3. **Expected Result:**
   - ✅ Header visible on all steps
   - ✅ No overlap at any step
   - ✅ "Step 1 of 3", "Step 2 of 3", etc. all work correctly

---

## ✅ Visual Inspection

### Test 20: Header Elements Visible
With cart open, verify you can see:
- ✅ Announcement bar text: "New seasonal menu now available!"
- ✅ Announcement bar close button (X)
- ✅ Logo/brand name
- ✅ Navigation items: Home, Menu, Loyalty, About, Blog, Contact
- ✅ Track button
- ✅ Call button  
- ✅ Log in button
- ✅ Order Now button

### Test 21: Cart Elements Not Cut Off
With cart open, verify cart shows:
- ✅ "Your Cart" title
- ✅ Step indicator ("Step 1 of 3")
- ✅ Cart items
- ✅ Quantity controls
- ✅ Remove buttons
- ✅ Subtotal
- ✅ Checkout button
- ✅ Close (X) button

---

## 🐛 Known Issues (Should NOT Occur)

If you see any of these, the fix didn't work:

- ❌ Cart covers announcement bar
- ❌ Cart covers navigation
- ❌ Can't click navigation while cart is open
- ❌ Header jumps when cart opens/closes
- ❌ Cart starts at very top of screen (top: 0)
- ❌ Cart overlaps "Track" or "Call" buttons
- ❌ Announcement bar not visible when cart is open
- ❌ Cart appears above header elements

---

## 📊 Test Results Template

**Date:** _____________  
**Browser:** _____________  
**Device/Screen Size:** _____________

| Test # | Test Name | Pass/Fail | Notes |
|--------|-----------|-----------|-------|
| 1 | Mobile Cart Drawer | ⬜ | |
| 2 | With Announcement Bar | ⬜ | |
| 3 | Without Announcement | ⬜ | |
| 4 | Navigation Functionality | ⬜ | |
| 5 | Desktop Sidebar | ⬜ | |
| 6 | Scrolling Behavior | ⬜ | |
| 7 | Announcement Toggle | ⬜ | |
| 11 | Z-Index Values | ⬜ | |
| 12 | Dialog Comparison | ⬜ | |
| 20 | Header Elements Visible | ⬜ | |
| 21 | Cart Elements Visible | ⬜ | |

---

## 🎯 Success Criteria

**All tests should show:**
- ✅ No overlap between cart and header
- ✅ All header elements accessible
- ✅ All cart elements visible
- ✅ Smooth animations
- ✅ Correct z-index values
- ✅ Responsive on all screen sizes

---

## 🚀 Quick Visual Test (30 seconds)

**The fastest way to verify the fix:**

1. Open site in mobile view
2. Go to `/menu`
3. Add item to cart
4. Click cart button
5. **Look at the top of the screen:**
   - Can you see the announcement bar? ✅
   - Can you see the navigation? ✅
   - Can you click "Track" or "Call"? ✅
   - Does the cart start below the header? ✅

**If all YES → Fix is working! 🎉**  
**If any NO → Check the fix implementation**

---

**Remember:** The cart should be a "drawer" that slides out from the side/bottom, not a "modal" that covers everything. The header should ALWAYS remain visible and accessible! 🎯
