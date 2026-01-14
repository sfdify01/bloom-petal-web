# Blog Admin System - Complete Documentation

## Overview

A secure, password-protected blog administration system with full CRUD capabilities, image uploads, live preview, and SEO management. **No public links** to the admin area - access only via direct URL.

## Quick Start

### Access the Admin

1. **Direct URL**: Navigate to `/admin`
2. **Password**: Set via environment variable (see Setup)
3. **No public links**: The admin area is intentionally hidden from navigation

### Default Credentials

**Development Password**: `changeme`  
**Production**: Set `ADMIN_PASSWORD` environment variable

## Features

### ✅ Security Features

- **Single password authentication** - Simple but secure
- **HttpOnly session cookies** - 12-hour expiration
- **No public links** - Admin area completely hidden
- **Protected API routes** - All admin endpoints require auth
- **SEO blocking** - `noindex` meta tags + robots.txt disallow
- **Session management** - Stored in Supabase KV store
- **CORS protection** - Proper headers on all endpoints

### ✅ Blog Management

- **Full CRUD** - Create, Read, Update, Delete posts
- **Rich editor** - Markdown support with live preview
- **Image uploads** - Direct to Supabase Storage
- **SEO fields** - Meta title, description, keywords
- **Auto-generation** - Slugs from titles, read time from content
- **Draft saving** - Auto-save to localStorage every 10s
- **Search & filter** - By title, author, category
- **Bulk operations** - Featured posts, categories

### ✅ Content Features

- **Markdown editor** - Full markdown syntax support
- **Live preview** - Side-by-side editor and preview
- **Image management** - Upload or URL entry
- **Tags system** - Multiple tags per post
- **Categories** - Recipe, Guide, News, Event
- **Featured posts** - Toggle featured status
- **Read time** - Auto-calculated from word count
- **Slug validation** - Unique slug enforcement

## File Structure

```
/pages/
  Admin.tsx                 # Main admin container
  /admin/
    Login.tsx              # Password login screen
    Dashboard.tsx          # Posts list & management
    Editor.tsx             # Post creation/editing

/lib/
  /admin/
    api-client.ts          # API client for admin operations

/supabase/functions/server/
  index.tsx                # Server routes (admin section added)
```

## Environment Variables

Add these to your Supabase Edge Function environment:

```bash
# Required
ADMIN_PASSWORD=your-secure-password-here
SESSION_SECRET=your-random-secret-key-here

# Optional (defaults shown)
ADMIN_RATE_LIMIT=20        # requests per 5 minutes
```

### Setting Environment Variables

**Via Supabase Dashboard:**
1. Go to Project Settings > Edge Functions
2. Add environment variables:
   - `ADMIN_PASSWORD`: Your secure password
   - `SESSION_SECRET`: Random 32+ character string

**Generate a secure SESSION_SECRET:**
```bash
# Using Node.js
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"

# Or use any password generator for 32+ chars
```

## Security Implementation

### Authentication Flow

```
1. User visits /admin
   ↓
2. Check for admin_session cookie
   ↓
3. If valid → Dashboard
   If invalid → Login screen
   ↓
4. Login with password
   ↓
5. Create session in KV store
   ↓
6. Set HttpOnly cookie (12h expiration)
   ↓
7. Access granted to dashboard & editor
```

### Session Management

**Storage**: Supabase KV store  
**Key Pattern**: `admin_session:{sessionId}`  
**Expiration**: 12 hours  
**Cleanup**: Auto-cleanup on expiry check

```typescript
// Session data structure
{
  userId: 'admin',
  expiry: timestamp,
  createdAt: timestamp
}
```

### Protected Routes

All routes require valid session:

- `GET /admin/posts` - List all posts
- `GET /admin/posts/:id` - Get single post
- `POST /admin/posts` - Create post
- `PUT /admin/posts/:id` - Update post
- `DELETE /admin/posts/:id` - Delete post
- `POST /admin/upload` - Upload image

## API Routes

### Authentication

#### POST `/make-server-a05c3297/admin/login`

Login with password.

**Request:**
```json
{
  "password": "your-password"
}
```

**Response:**
```json
{
  "success": true
}
```

**Sets Cookie:** `admin_session={sessionId}`

---

#### POST `/make-server-a05c3297/admin/logout`

Logout and clear session.

**Response:**
```json
{
  "success": true
}
```

**Clears Cookie:** `admin_session`

---

#### GET `/make-server-a05c3297/admin/check`

Check if user is authenticated.

**Response:**
```json
{
  "authenticated": true
}
```

### Blog Posts

#### GET `/make-server-a05c3297/admin/posts`

List all blog posts.

**Response:**
```json
{
  "posts": [
    {
      "id": "uuid",
      "slug": "post-slug",
      "title": "Post Title",
      "category": "Recipe",
      "author": "Chef Name",
      "date": "2025-01-20",
      "featured": false,
      "updatedAt": "2025-01-20T12:00:00Z"
    }
  ]
}
```

---

#### GET `/make-server-a05c3297/admin/posts/:id`

Get single post by ID.

**Response:**
```json
{
  "id": "uuid",
  "slug": "post-slug",
  "title": "Post Title",
  "subtitle": "Post subtitle",
  "category": "Recipe",
  "author": "Chef Name",
  "date": "2025-01-20",
  "image": "https://...",
  "tags": ["tag1", "tag2"],
  "excerpt": "Brief description...",
  "content": "Full markdown content...",
  "meta_title": "SEO Title",
  "meta_description": "SEO description",
  "keywords": ["keyword1", "keyword2"],
  "featured": false,
  "readTime": 5,
  "createdAt": "2025-01-20T12:00:00Z",
  "updatedAt": "2025-01-20T12:00:00Z"
}
```

---

#### POST `/make-server-a05c3297/admin/posts`

Create new blog post.

**Request:** (Same structure as GET response, without `id`, `createdAt`, `updatedAt`)

**Response:**
```json
{
  "id": "uuid",
  "success": true
}
```

**Validation:**
- `title` required
- `slug` required & unique
- `excerpt` required
- `content` required

---

#### PUT `/make-server-a05c3297/admin/posts/:id`

Update existing post.

**Request:** (Partial updates allowed)

**Response:**
```json
{
  "success": true
}
```

---

#### DELETE `/make-server-a05c3297/admin/posts/:id`

Delete post.

**Response:**
```json
{
  "success": true
}
```

### Image Upload

#### POST `/make-server-a05c3297/admin/upload`

Upload image to Supabase Storage.

**Request:** `multipart/form-data`
- `image`: File (image/*)
- `slug`: String (for filename)

**Response:**
```json
{
  "url": "https://signed-url...",
  "path": "slug-timestamp.jpg"
}
```

**Storage:**
- Bucket: `make-a05c3297-blog-images`
- Path: `{slug}-{timestamp}.{ext}`
- Signed URL: Valid for 1 year

## Admin Dashboard

### Features

- **Posts list** with search and category filtering
- **Quick stats** - Total posts, featured count, categories
- **Inline actions** - Edit, Delete (with confirmation)
- **Responsive design** - Works on mobile and desktop
- **Real-time search** - Filters as you type
- **Category dropdown** - Filter by category

### UI Components

**Top Bar:**
- Title + description
- Logout button

**Toolbar:**
- Search input
- Category filter dropdown
- "New Post" button

**Posts Table:**
- Title (with featured badge)
- Category badge
- Date
- Author
- Last updated
- Actions (Edit | Delete)

**Stats Cards:**
- Total posts
- Featured posts
- Category count

## Blog Editor

### Features

**Basic Information:**
- Title (auto-generates slug)
- Slug (editable, unique validation)
- Subtitle
- Category (dropdown)
- Author
- Date picker
- Read time (auto-calculated)
- Featured toggle

**Image:**
- URL input
- OR file upload (direct to Supabase)
- Preview thumbnail

**Tags:**
- Add multiple tags
- Remove individually
- Enter key support

**Content:**
- Excerpt (160 char limit with counter)
- Markdown editor (full syntax)
- Word count + read time display

**SEO:**
- Meta title (70 char limit)
- Meta description (170 char limit with counter)
- Keywords (multiple)

**Actions:**
- Save (create or update)
- Preview (opens /blog/{slug} in new tab)
- Show/Hide live preview
- Back to dashboard

### Auto-Features

**Auto-slug generation:**
- Converts title to URL-friendly slug
- Lowercase, removes special chars
- Replaces spaces with hyphens
- Only for new posts (editable)

**Auto-save:**
- Saves draft to localStorage every 10s
- Shows "Unsaved changes" indicator
- Cleared on successful save

**Auto read-time:**
- Calculates from word count
- 200 words per minute
- Updates live as you type

### Validation

**Required fields:**
- Title ✓
- Slug ✓ (must be unique)
- Excerpt ✓
- Content ✓

**Slug uniqueness:**
- Checked server-side
- Returns error if duplicate
- Suggests alternatives (not implemented yet)

## Live Preview

### Features

- **Side-by-side** - Editor on left, preview on right
- **Real-time updates** - Updates as you type
- **Full rendering** - Uses same components as public blog
- **Markdown parsing** - Shows final formatted content
- **Image preview** - Shows uploaded/URL images
- **Responsive** - Can be toggled on/off

### Preview Includes

- Featured image (if set)
- Category badge
- Title + subtitle
- Author, date, read time
- Excerpt (italicized)
- Full markdown content

## Data Storage

### Current Implementation: KV Store

**Storage Key:** `blog_posts`  
**Format:** JSON array of post objects

```typescript
await kv.set('blog_posts', JSON.stringify([
  { /* post 1 */ },
  { /* post 2 */ },
  // ...
]));
```

### Migrating Existing Posts

If you have existing posts in `/data/sample/blog.json`:

```typescript
// Run once to migrate
import { kv } from './supabase/functions/server/kv_store.tsx';
import blogData from './data/sample/blog.json';

await kv.set('blog_posts', JSON.stringify(blogData.posts));
```

Or use the admin to recreate posts manually with the editor.

## Image Storage

### Supabase Storage

**Bucket:** `make-a05c3297-blog-images`  
**Privacy:** Private (signed URLs)  
**Size Limit:** 10MB per file  
**Signed URL Expiry:** 1 year  

**Upload Flow:**
1. User selects image in editor
2. File uploaded to Supabase Storage
3. Unique filename: `{slug}-{timestamp}.{ext}`
4. Signed URL generated (1 year expiry)
5. URL inserted into post image field

**Manual URLs:**
- Can paste any image URL instead of uploading
- Supports Unsplash, Figma assets, etc.

## SEO & Security

### Robots.txt

Add to `/public/robots.txt`:

```
User-agent: *
Disallow: /admin
Disallow: /admin/*
```

### Meta Tags

All admin pages include:

```html
<meta name="robots" content="noindex,nofollow" />
```

### Security Headers

Server responses include:
- `X-Frame-Options: DENY` (admin pages)
- `Cache-Control: no-store` (admin pages)
- `Set-Cookie: HttpOnly; Secure; SameSite=Strict`

### No Public Links

**Intentionally hidden:**
- No navigation links to /admin
- Not in sitemap
- Not in footer
- Access only via direct URL entry

## Usage Guide

### Creating a Blog Post

1. Navigate to `/admin`
2. Login with password
3. Click "New Post"
4. Fill in required fields:
   - Title (slug auto-generates)
   - Excerpt
   - Content (markdown)
5. Optional:
   - Upload image or paste URL
   - Add tags
   - Set featured status
   - Fill SEO fields
6. Click "Save Post"
7. Post appears on `/blog`

### Editing a Post

1. Navigate to `/admin`
2. Find post in list
3. Click "Edit"
4. Make changes
5. Click "Save Post"
6. Changes reflected immediately

### Deleting a Post

1. Navigate to `/admin`
2. Find post in list
3. Click "Delete"
4. Click "Delete" again to confirm
5. Post removed from blog

### Uploading Images

**Method 1: Upload**
1. In editor, click "Upload Image"
2. Select file
3. Wait for upload
4. URL auto-filled

**Method 2: URL**
1. In editor, paste image URL
2. Preview shows image
3. Save post

### Using Markdown

**Supported syntax:**

```markdown
## Heading 2
### Heading 3

**Bold text**

- Bullet point
- Another point

1. Numbered item
2. Another item

This is a paragraph.

Another paragraph.
```

## Troubleshooting

### Can't login

**Check:**
1. Password matches `ADMIN_PASSWORD` env var
2. Session cookies enabled in browser
3. Server logs for errors

**Solution:**
- Verify environment variable is set
- Try different browser
- Clear cookies and try again

### Posts not saving

**Check:**
1. All required fields filled
2. Slug is unique
3. Network tab for API errors

**Solution:**
- Check server logs
- Verify KV store access
- Ensure Supabase connection

### Images not uploading

**Check:**
1. File is valid image format
2. File size under 10MB
3. Supabase Storage bucket exists

**Solution:**
- Check server logs
- Verify bucket `make-a05c3297-blog-images` exists
- Check Supabase Storage permissions

### Session expired

**Behavior:**
- Automatically redirected to login
- Session expires after 12 hours

**Solution:**
- Re-enter password
- Session renewed for 12 hours

## Advanced Usage

### Bulk Import

To import posts programmatically:

```typescript
import { adminApi } from './lib/admin/api-client';

// Login first
await adminApi.login('your-password');

// Import posts
for (const post of existingPosts) {
  await adminApi.createPost(post);
}
```

### Export Posts

```typescript
import { adminApi } from './lib/admin/api-client';

const { posts } = await adminApi.getPosts();
console.log(JSON.stringify(posts, null, 2));
```

### Custom Categories

Edit `/pages/admin/Editor.tsx`:

```typescript
const CATEGORIES = ['Recipe', 'Guide', 'News', 'Event', 'YourCategory'];
```

## Maintenance

### Clear Old Sessions

Sessions auto-expire after 12 hours. To manually clear:

```typescript
// In server or admin tool
const sessions = await kv.getByPrefix('admin_session:');
for (const session of sessions) {
  await kv.del(session.key);
}
```

### Backup Posts

```typescript
// Regular backup
const { posts } = await adminApi.getPosts();
localStorage.setItem('blog_backup', JSON.stringify(posts));
```

### Monitor Usage

Check server logs for:
- Login attempts
- API errors
- Upload failures

## Security Best Practices

1. **Change default password** immediately
2. **Use strong SESSION_SECRET** (32+ random chars)
3. **HTTPS only** in production
4. **Regular backups** of blog posts
5. **Monitor access logs** for unauthorized attempts
6. **Keep passwords secure** - don't commit to git

## Future Enhancements

Possible additions:

- [ ] Multiple admin users with different roles
- [ ] Bulk operations (delete, feature, category change)
- [ ] Post scheduling (publish date/time)
- [ ] Media library for image management
- [ ] Draft status (published vs. draft)
- [ ] Revision history
- [ ] Preview before publish
- [ ] Analytics dashboard
- [ ] Comment moderation
- [ ] Custom fields for posts

## Support

For issues or questions:

1. Check server logs in Supabase dashboard
2. Review this documentation
3. Check browser console for errors
4. Verify environment variables are set

## Conclusion

The admin system provides a complete, secure blog management solution with:

✅ Password protection  
✅ Full CRUD operations  
✅ Image uploads  
✅ Live preview  
✅ SEO management  
✅ No public access  
✅ Session-based auth  
✅ Auto-save drafts  

Access it at `/admin` and start managing your blog content!
