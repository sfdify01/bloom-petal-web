# Fix Cart Drawer Always Open Issue

The cart drawer is staying open because it's stored in localStorage with `atomWithStorage`.

## Quick Fix (Run in Browser Console):

```javascript
localStorage.removeItem('tabsy-cart-drawer');
location.reload();
```

## Or manually:
1. Open DevTools (F12)
2. Go to Application tab
3. Find Local Storage
4. Delete `tabsy-cart-drawer` key
5. Refresh page

The drawer should now be closed by default.
