# Blog Deduplication - Quick Start

## 🚀 Remove Duplicate Blog Posts in 3 Steps

---

## Step 1: Access Admin
Navigate to `/admin` and login with your password.

---

## Step 2: Scan for Duplicates
Click the **"Remove Duplicates"** button in the toolbar.

The system will:
- Scan all blog posts
- Find exact duplicates
- Show preview (no changes made yet)

---

## Step 3: Review & Confirm

### If No Duplicates Found ✅
- Toast message: "No duplicates found! 🎉"
- You're done!

### If Duplicates Found ⚠️
A dialog will show:
- How many duplicates found
- Which posts will be kept (✅ green)
- Which posts will be removed (🗑️ red)
- Post IDs and update dates

**Actions:**
- **Cancel** - Close dialog, no changes
- **Remove X Duplicate(s)** - Execute removal

---

## What Gets Removed?

Two posts are duplicates if **all** match:
- ✅ Same title (case-insensitive)
- ✅ Same content (SHA-256 hash)
- ✅ Same slug OR same image URL

**What Gets Kept:**
- Most recently updated post
- If tied, smallest post ID

**What's Safe:**
- Unique posts (never removed)
- Featured status (preserved)
- Near-duplicates (kept as separate posts)

---

## Example

### Before Deduplication
```
1. "Italian Meatballs" (updated: Feb 10, 2025, 2:00 PM) ← KEEP
2. "Italian Meatballs" (updated: Feb 10, 2025, 1:00 PM) ← REMOVE
3. "Italian Meatballs" (updated: Feb 9, 2025) ← REMOVE
```

### After Deduplication
```
1. "Italian Meatballs" (updated: Feb 10, 2025, 2:00 PM) ✅
```

**Result:** 2 duplicates removed, 1 canonical post kept

---

## Safety Features

✅ **Dry-run first** - Preview before any changes  
✅ **Admin-only** - Password protected  
✅ **Audit logs** - Every run is logged  
✅ **Conservative** - Only exact duplicates removed  
✅ **Smart preservation** - Keeps most recent version  

---

## Troubleshooting

### "No duplicates found" but I see duplicates
- Check if content is **exactly** the same
- Title must match (case doesn't matter)
- Slug or image must also match

### Wrong post was kept
- System keeps most recently updated
- Check `updatedAt` timestamps
- If tied, smallest `id` wins

### Button disabled
- Need at least 1 post to scan
- Wait for posts to load

---

## API (Advanced)

```typescript
import { adminApi } from './lib/admin/api-client';

// Preview
const preview = await adminApi.deduplicateBlogs(true);

// Execute
const result = await adminApi.deduplicateBlogs(false);

// View logs
const logs = await adminApi.getDeduplicationLogs();
```

---

## Need Help?

See full documentation: [BLOG_DEDUPLICATION_SYSTEM.md](./BLOG_DEDUPLICATION_SYSTEM.md)

---

**That's it! Keep your blog clean and duplicate-free.** 🎉
