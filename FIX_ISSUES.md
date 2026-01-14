# Fix Both Issues

## Issue 1: Products Not Loading ❌

**Problem**: Menu displays "No products available at this time"

**Root Cause**: Menu data hasn't been seeded into Supabase database yet. The app fetches menu from Supabase Edge Function `/menu`, not from local JSON files.

**Fix**: Run the Supabase migration to seed menu data:

```bash
# Apply the migration to seed menu data into Supabase
supabase db push

# OR if you need to apply specific migration:
supabase migration up
```

This will execute `/supabase/migrations/20251111_seed_menu_from_json.sql` which loads data from `/supabase/seed/menu.json` into your Supabase database.

**Verify**: After running the migration, refresh your browser at `http://localhost:3001/menu` and you should see products.

---

## Issue 2: Cart Drawer Always Open ❌

**Problem**: Cart sidebar is always open, even on page load

**Root Cause**: The `cartDrawerAtom` uses `atomWithStorage` which persists to localStorage. During testing, it was set to `true` and stayed that way.

**Fix**: Clear the localStorage value. Open browser console (F12) and run:

```javascript
localStorage.removeItem('tabsy-cart-drawer');
location.reload();
```

**Or** just clear all Tabsy data:

```javascript
Object.keys(localStorage).forEach(key => {
  if (key.startsWith('tabsy-')) {
    localStorage.removeItem(key);
  }
});
location.reload();
```

---

## Quick Fix Script

Run this in your browser console to fix both issues at once (after running the Supabase migration):

```javascript
// Fix cart drawer
localStorage.setItem('tabsy-cart-drawer', 'false');
location.reload();
```

---

## Summary

1. **Run**: `supabase db push` to seed menu data into Supabase
2. **Run in browser console**: `localStorage.removeItem('tabsy-cart-drawer'); location.reload();`
3. **Refresh**: Visit http://localhost:3001/menu

Your products should now load and cart drawer should be closed by default!
