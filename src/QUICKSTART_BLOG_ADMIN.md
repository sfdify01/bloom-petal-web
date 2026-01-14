# 🚀 Blog Admin - Quick Start Guide

## Step-by-Step Setup (5 minutes)

### 1️⃣ Deploy the Server

The blog system requires the Supabase Edge Function to be deployed:

```bash
supabase functions deploy server
```

**That's it!** The server is now ready.

---

### 2️⃣ Migrate Your Posts

1. **Go to:** `/migrate-blog`
2. **Click:** "Migrate Posts"
3. **Wait:** A few seconds while 7 posts are copied to the database
4. **Done!** You'll see a success message

---

### 3️⃣ Login to Admin

1. **Go to:** `/admin`
2. **Password:** `changeme`
3. **You're in!** See your blog dashboard

---

### 4️⃣ Manage Your Blog

**View all posts:**
- See the list of all blog posts in the dashboard

**Create a new post:**
- Click "New Post"
- Fill in title, content, category, etc.
- Upload an image (optional)
- Click "Save"

**Edit a post:**
- Click any post in the list
- Make your changes
- Click "Save"

**Delete a post:**
- Click the trash icon
- Click again to confirm

**Remove duplicates:**
- Click "Check for Duplicates"
- Review the preview
- Click "Remove Duplicates" if needed

---

## 🎯 What You Can Do

### In the Admin Dashboard (`/admin`)

✅ Create new blog posts  
✅ Edit existing posts  
✅ Delete posts  
✅ Upload images  
✅ Add SEO metadata  
✅ Organize with categories & tags  
✅ Mark posts as featured  
✅ Remove duplicate posts  

### On Your Website

✅ View all posts at `/blog`  
✅ Read individual posts at `/blog/:slug`  
✅ Posts update immediately after editing  
✅ Automatic fallback if server is down  

---

## 📝 Creating Your First Post

1. **Login** to `/admin`
2. **Click** "New Post"
3. **Fill in:**
   - **Title:** "My Amazing Recipe"
   - **Subtitle:** "Quick and delicious"
   - **Category:** Recipe
   - **Author:** Your name
   - **Excerpt:** Short preview text
   - **Content:** Full post content (supports Markdown!)
4. **Upload Image** (optional but recommended)
5. **Click** "Save"
6. **Visit** `/blog` to see it live!

---

## 🖼️ Adding Images

### Option 1: Upload from Admin
1. In the post editor, click "Upload Image"
2. Select your image file
3. Wait for upload
4. Image URL is automatically added

### Option 2: Use Unsplash URLs
Paste any Unsplash image URL directly into the "Image URL" field.

### Option 3: Use figma:asset
If you have Figma imported images, use the `figma:asset/...` path.

---

## 📊 Current Blog Posts

After migration, you'll have these 7 posts:

1. Uzbek Plov Recipe
2. Best Shashlik Recipe
3. **Kazan Kebab** (Featured)
4. Why Americans Love Steak
5. **How to Choose the Best Steak** (Featured)
6. Italian Meatballs
7. Best Halal Burgers

All ready to edit or use as templates for new posts!

---

## 🔧 Troubleshooting

**"Failed to fetch" error?**
→ Deploy the server: `supabase functions deploy server`

**Can't login?**
→ Password is: `changeme`

**Posts not showing on website?**
→ Go to `/migrate-blog` and migrate your posts

**Want to change password?**
→ Set environment variable: `ADMIN_PASSWORD=your-password`

---

## 🎉 You're All Set!

Your blog is now fully connected to the admin dashboard. You can:

- ✅ Create posts through `/admin`
- ✅ View them on `/blog`
- ✅ Edit anytime
- ✅ Upload images
- ✅ Manage SEO

**Next:** Start creating fresh content for your customers! 🚀
