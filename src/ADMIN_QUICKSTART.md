# Admin System - Quick Start Guide

## 🚀 5-Minute Setup

### 1. Set Environment Variables

Go to your Supabase Dashboard → Project Settings → Edge Functions:

```bash
ADMIN_PASSWORD=your-secure-password
SESSION_SECRET=random-32-char-string
```

**Generate SESSION_SECRET:**
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

### 2. Deploy Server Updates

The admin routes are already added to `/supabase/functions/market-server/index.tsx`. Deploy:

```bash
# If using Supabase CLI
supabase functions deploy server

# Or push via git (if auto-deploy is enabled)
git add .
git commit -m "Add admin system"
git push
```

### 3. Add to robots.txt

Create or update `/public/robots.txt`:

```
User-agent: *
Disallow: /admin
Disallow: /admin/*
```

### 4. Access Admin

Navigate to: **`/admin`**

- Enter your password
- Start managing blog posts!

## 📝 First Time Use

### Create Your First Post

1. Click "New Post"
2. Fill in:
   - **Title**: "Welcome to Our Blog"
   - **Excerpt**: "A brief intro..."
   - **Content**: Write in markdown
3. Upload an image (optional)
4. Click "Save Post"
5. View at `/blog/welcome-to-our-blog`

### Migrate Existing Posts

If you have posts in `/data/sample/blog.json`, you can import them:

**Option 1: Manual (Recommended)**
- Use admin to recreate each post
- Better for verification and testing

**Option 2: Programmatic**
```typescript
// One-time migration script
import { kv } from './supabase/functions/market-server/kv_store.ts';
import blogData from './data/sample/blog.json';

// Add IDs and timestamps
const posts = blogData.posts.map(post => ({
  ...post,
  id: crypto.randomUUID(),
  createdAt: new Date().toISOString(),
  updatedAt: new Date().toISOString(),
}));

await kv.set('blog_posts', JSON.stringify(posts));
```

## 🎯 Key Features

### Dashboard
- **Search**: Filter by title or author
- **Category Filter**: View posts by category
- **Stats**: See total posts, featured count
- **Quick Actions**: Edit or delete posts

### Editor
- **Markdown Support**: Full syntax (headers, lists, bold, etc.)
- **Live Preview**: See changes in real-time
- **Auto-Slug**: Generated from title
- **Auto-Save**: Drafts saved every 10s
- **Image Upload**: Direct to Supabase Storage
- **SEO Fields**: Meta title, description, keywords

### Security
- **Password Protected**: Single secure password
- **Session-Based**: 12-hour expiry
- **No Public Links**: Hidden from navigation
- **SEO Blocked**: noindex meta tags

## 📚 Common Tasks

### Upload an Image

1. In editor, scroll to "Featured Image"
2. Click "Upload Image"
3. Select file
4. Wait for upload
5. URL auto-fills

### Add Tags

1. In editor, scroll to "Tags"
2. Type tag name
3. Press Enter or click "Add"
4. Repeat for more tags
5. Remove with X button

### Make Post Featured

1. In editor, find "Featured post" toggle
2. Turn on
3. Save post
4. Post shows with star badge

### Change Category

1. In editor, find "Category" dropdown
2. Select: Recipe, Guide, News, or Event
3. Save post

### SEO Optimization

1. Fill "Meta Title" (60 chars max)
2. Fill "Meta Description" (160 chars max)
3. Add keywords (important search terms)
4. Save post

## 🔒 Security Checklist

- [ ] Changed `ADMIN_PASSWORD` from default
- [ ] Set secure `SESSION_SECRET` (32+ chars)
- [ ] Added `/admin` to robots.txt
- [ ] Verified no public links to /admin
- [ ] Tested login/logout flow
- [ ] Tested post creation
- [ ] Tested image upload
- [ ] Backed up existing blog data

## 🐛 Troubleshooting

### Can't Login
- Check `ADMIN_PASSWORD` environment variable
- Try clearing browser cookies
- Check browser console for errors

### Images Won't Upload
- Verify file is under 10MB
- Check Supabase Storage bucket exists
- View server logs in Supabase dashboard

### Posts Not Saving
- Ensure all required fields filled (title, slug, excerpt, content)
- Check for duplicate slug
- Verify network connection

### Session Keeps Expiring
- Normal after 12 hours
- Re-login to get new session
- Check for browser privacy settings blocking cookies

## 📖 Learn More

See `ADMIN_SYSTEM.md` for complete documentation including:
- Full API reference
- Advanced usage
- Data migration
- Security details
- Maintenance tasks

## ✅ You're Ready!

Your blog admin is now set up and ready to use at `/admin`.

**Next Steps:**
1. Create your first post
2. Test the editor features
3. Upload some images
4. Configure SEO settings
5. Publish content to `/blog`

Happy blogging! 🎉
