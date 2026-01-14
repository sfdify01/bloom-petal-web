# Blog Deduplication System

## Overview

A comprehensive system for detecting and removing exact duplicate blog posts while preserving one canonical copy per duplicate group. The system uses SHA-256 content hashing, provides dry-run preview, and maintains complete audit logs.

---

## Features

✅ **Exact Duplicate Detection**
- Normalized title comparison (trim, lowercase, collapse whitespace)
- SHA-256 content hashing for accurate matching
- Slug and image URL matching
- Optional author and date comparison

✅ **Smart Preservation**
- Keeps the most recently updated post (`updatedAt`)
- Tie-breaks using smallest `id` for stability
- Never removes unique posts

✅ **Safety First**
- **Dry-run mode** shows what would be removed without making changes
- Full preview with detailed duplicate group analysis
- Admin authentication required
- Comprehensive audit logging

✅ **User-Friendly Admin UI**
- One-click deduplication scan
- Visual preview of duplicates before removal
- Color-coded keep/remove indicators
- Post count and statistics

---

## Usage

### From Admin Dashboard

1. **Navigate to Admin**
   ```
   /admin
   ```

2. **Login** with your admin password

3. **Click "Remove Duplicates"** button in the toolbar

4. **Review Preview**
   - See which posts will be removed
   - See which posts will be kept
   - View duplicate groupings
   - Check post dates and IDs

5. **Confirm Removal** (or Cancel)
   - Click "Remove X Duplicate(s)" to execute
   - Click "Cancel" to abort

6. **Results**
   - Toast notification confirms removal
   - Post list automatically refreshes
   - Duplicates are gone

---

## How It Works

### Duplicate Detection Algorithm

```typescript
// 1. Normalize title
const titleNorm = normalize(post.title); // trim, lowercase, collapse spaces

// 2. Hash content
const content = typeof post.content === 'string' 
  ? post.content 
  : Array.isArray(post.content) 
    ? post.content.join('\n') 
    : '';
const hash = sha256(content);

// 3. Build unique key
const key = `${titleNorm}|${hash}|${slug}|${image}`;

// 4. Group by key
groups[key].push(post);

// 5. For each group with > 1 post:
//    - Sort by updatedAt DESC, then id ASC
//    - Keep first, remove rest
```

### Definition of "Exact Duplicate"

Two posts are considered duplicates if **ALL** of the following match:

| Field | Comparison | Normalization |
|-------|------------|---------------|
| **Title** | Equal | Trim, lowercase, collapse spaces |
| **Content** | Equal | SHA-256 hash (byte-perfect) |
| **Slug** | Equal | Exact string match |
| **Image** | Equal | Exact URL match |

**Optional Criteria** (configurable):
- Same `author`
- Same `date` (±1 day tolerance)

---

## API Reference

### Server Routes

#### `POST /admin/dedupe-blogs`

Scan for duplicates and optionally remove them.

**Authentication:** Required (admin session)

**Request Body:**
```json
{
  "dryRun": true  // false to actually remove duplicates
}
```

**Response:**
```json
{
  "ok": true,
  "dryRun": true,
  "removed": 5,
  "kept": 15,
  "details": [
    {
      "keepId": "abc123",
      "keepTitle": "How to Choose the Best Steak",
      "keepUpdated": "2025-02-10T12:00:00Z",
      "removedIds": ["def456", "ghi789"],
      "removedCount": 2,
      "duplicateKey": "how to choose the best steak"
    }
  ],
  "auditLogKey": "blog_dedupe_log:1735689600000",
  "message": "DRY RUN: Would remove 5 duplicate posts"
}
```

#### `GET /admin/dedupe-logs`

Retrieve deduplication audit logs.

**Authentication:** Required (admin session)

**Response:**
```json
{
  "logs": [
    {
      "timestamp": "2025-02-10T12:00:00Z",
      "dryRun": false,
      "totalPosts": 20,
      "duplicateGroups": 3,
      "postsToRemove": 5,
      "postsToKeep": 15,
      "details": [...]
    }
  ]
}
```

---

## Client API

### `adminApi.deduplicateBlogs(dryRun)`

```typescript
import { adminApi } from './lib/admin/api-client';

// Dry run (preview only)
const preview = await adminApi.deduplicateBlogs(true);
console.log(`Would remove ${preview.removed} duplicates`);

// Execute (actually remove)
const result = await adminApi.deduplicateBlogs(false);
console.log(`Removed ${result.removed} duplicates`);
```

### `adminApi.getDeduplicationLogs()`

```typescript
const logs = await adminApi.getDeduplicationLogs();
console.log(`${logs.logs.length} deduplication runs`);
```

---

## Data Storage

### Blog Posts

Stored in KV store under key: `blog_posts`

```json
[
  {
    "id": "abc123",
    "slug": "my-post",
    "title": "My Post",
    "content": "...",
    "image": "https://...",
    "author": "Chef Marco",
    "date": "2025-02-10",
    "createdAt": "2025-02-10T12:00:00Z",
    "updatedAt": "2025-02-10T14:30:00Z"
  }
]
```

### Audit Logs

Stored in KV store under keys: `blog_dedupe_log:<timestamp>`

```json
{
  "timestamp": "2025-02-10T12:00:00Z",
  "dryRun": false,
  "totalPosts": 20,
  "duplicateGroups": 3,
  "postsToRemove": 5,
  "postsToKeep": 15,
  "details": [...]
}
```

---

## Safety Features

### 1. Dry-Run First
- Always defaults to `dryRun: true`
- Shows exact preview before making changes
- No database modifications until confirmed

### 2. Admin Authentication
- All routes require valid admin session
- Protected with password authentication
- Session expires after 12 hours

### 3. Audit Trail
- Every deduplication run is logged
- Includes timestamp, mode (dry/live), and results
- Logs persisted in KV store
- Retrievable via API

### 4. Conservative Matching
- Only removes EXACT duplicates
- Near-duplicates (similar titles, different content) are preserved
- Byte-perfect content comparison via SHA-256

### 5. Smart Preservation
- Always keeps most recently updated version
- Stable tie-breaking (smallest ID)
- Never removes unique posts

---

## Examples

### Example 1: No Duplicates

**Scenario:** Blog has 10 unique posts

**Result:**
```json
{
  "removed": 0,
  "kept": 10,
  "details": [],
  "message": "No posts to deduplicate"
}
```

### Example 2: Found Duplicates (Dry Run)

**Scenario:** 3 posts with same title and content

**Result:**
```json
{
  "dryRun": true,
  "removed": 2,
  "kept": 1,
  "details": [{
    "keepId": "abc123",
    "keepTitle": "Italian Meatballs",
    "keepUpdated": "2025-02-10T14:00:00Z",
    "removedIds": ["def456", "ghi789"],
    "removedCount": 2
  }]
}
```

### Example 3: Execute Removal

**Scenario:** User confirms removal after dry run

**Result:**
```json
{
  "dryRun": false,
  "removed": 2,
  "kept": 1,
  "message": "Removed 2 duplicate posts"
}
```

---

## Troubleshooting

### Posts Not Detected as Duplicates

**Problem:** Expected duplicates not detected

**Check:**
1. Content must be **byte-perfect** identical
2. Title normalization: "Best Steak" = "best  steak" = "BEST STEAK"
3. Slug or image must also match
4. Check audit log for duplicate key

**Debug:**
```typescript
// Log the duplicate key
console.log(`${titleNorm}|${hash}|${slug}|${image}`);
```

### Duplicates Not Removed

**Problem:** Dry run shows duplicates, but execute doesn't remove

**Check:**
1. Ensure `dryRun: false` in request
2. Check admin authentication (session may have expired)
3. Check server logs for errors
4. Verify KV store write permissions

### Wrong Post Kept

**Problem:** Older post kept instead of newer

**Check:**
1. Verify `updatedAt` timestamps
2. If `updatedAt` is missing, check `createdAt`
3. Tie-break uses smallest `id` (lexicographic sort)

---

## Best Practices

### 1. Always Dry Run First
```typescript
// ✅ Good
const preview = await adminApi.deduplicateBlogs(true);
if (preview.removed > 0) {
  // Review results
  const result = await adminApi.deduplicateBlogs(false);
}

// ❌ Bad
const result = await adminApi.deduplicateBlogs(false); // No preview!
```

### 2. Review Audit Logs Periodically
```typescript
const logs = await adminApi.getDeduplicationLogs();
console.log(`Total dedupe runs: ${logs.logs.length}`);
```

### 3. Backup Before Large Operations
- Export blog posts to JSON
- Store in version control or external backup
- Can restore if needed

### 4. Monitor Post Counts
- Track total posts before/after
- Verify expected reduction
- Check "Featured" count doesn't drop unexpectedly

---

## Performance

- **Speed:** O(n log n) where n = number of posts
- **Memory:** O(n) for duplicate grouping
- **Hashing:** ~1ms per post (SHA-256)
- **Typical Runtime:** <100ms for 100 posts

---

## Future Enhancements

### Potential Features

1. **Near-Duplicate Detection**
   - Fuzzy title matching (Levenshtein distance)
   - Content similarity (cosine similarity)
   - Image perceptual hashing

2. **Batch Operations**
   - Merge duplicate metadata
   - Redirect old slugs to canonical
   - Preserve comment/view counts

3. **Scheduling**
   - Auto-dedupe on cron schedule
   - Email notifications
   - Slack/Discord webhooks

4. **Advanced Filters**
   - Dedupe by category only
   - Dedupe by date range
   - Exclude featured posts

5. **UI Improvements**
   - Side-by-side diff view
   - Manual merge tool
   - Bulk selection

---

## Related Documentation

- [ADMIN_QUICKSTART.md](./ADMIN_QUICKSTART.md) - Admin setup guide
- [ADMIN_SYSTEM.md](./ADMIN_SYSTEM.md) - Complete admin documentation
- [BLOG_IMAGE_STORAGE.md](./BLOG_IMAGE_STORAGE.md) - Image upload system

---

## Summary

The blog deduplication system provides:

✅ Exact duplicate detection using SHA-256 hashing  
✅ Safe dry-run preview before removal  
✅ Smart preservation of most recent versions  
✅ Complete audit logging  
✅ User-friendly admin interface  
✅ 100% admin-authenticated  

**Use it to keep your blog clean and free of duplicate content!**
