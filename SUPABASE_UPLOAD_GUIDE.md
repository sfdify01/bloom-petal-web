# Supabase Storage Upload Guide

## Step-by-Step: Upload Images to Supabase Dashboard

### 1. Go to Supabase Dashboard

Open: **https://supabase.com/dashboard**

Login with your account.

### 2. Select Your Project

Click on your project (the one for Shahirizada Meat Market)

### 3. Navigate to Storage

On the left sidebar, click:
**Storage** (the icon looks like a folder/database)

### 4. Create a Bucket (if not exists)

If you don't have a `menu-images` bucket:

1. Click **"New bucket"** (green button, top right)
2. Enter bucket name: `menu-images`
3. Set as **Public bucket** ✅ (very important!)
4. File size limit: `5 MB`
5. Allowed MIME types: `image/jpeg, image/png, image/webp`
6. Click **"Create bucket"**

### 5. Upload Images

1. Click on the `menu-images` bucket
2. Click **"Upload file"** button (top right)
3. Select your images from `/public/images/products/`
4. Upload them with these exact names:

```
beef-ribeye.jpg
beef-ground.jpg
lamb-chops.jpg
beef-sirloin.jpg
beef-kofta.jpg
lamb-kebab.jpg
basmati-rice.jpg
olive-oil.jpg
spice-mix.jpg
pita-bread.jpg
medjool-dates.jpg
fresh-hummus.jpg
premium-saffron.jpg
turkish-delight.jpg
halal-cheese.jpg
honey.jpg
```

**IMPORTANT:** The filename must match the item ID from menu.json!

### 6. Get Public URLs

After uploading, you'll see your images in the list.

Each image will have a public URL like:
```
https://[your-project].supabase.co/storage/v1/object/public/menu-images/beef-ribeye.jpg
```

### 7. Copy Your Project URL

You'll need this for the next step:
- Go to **Settings** (left sidebar)
- Click **API**
- Copy the **Project URL** (looks like: `https://xxxxx.supabase.co`)
- Copy the **service_role key** (keep this secret!)

## Alternative: Bulk Upload via Dashboard

You can also:
1. Select multiple files at once
2. Drag and drop into the bucket
3. They'll all upload together

## View Your Uploaded Images

After uploading, click on any image to see:
- Preview
- Public URL
- Download option
- Delete option

## Next Step

After uploading, run the update script to point your menu to these images!
