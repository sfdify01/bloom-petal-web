# Upload Product Images to Supabase

## ✅ What's Done

1. **Cart fee calculation updated** - Now shows combined "Application Fee" (Stripe 2.9% + $0.30 + Platform 1%)
2. **Menu URLs updated** - All menu.json files now point to Supabase Storage
3. **Bucket created** - `menu-images` bucket is ready and PUBLIC

## 📤 Upload Your Images

### Option 1: Supabase Dashboard (Easiest)

1. Go to: **https://supabase.com/dashboard/project/cdfllxxtgguyveowmdis/storage/buckets/menu-images**

2. Click **"Upload"** button (top right)

3. Upload these 16 images with **exact filenames**:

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
dates.jpg
hummus.jpg
saffron.jpg
turkish-delight.jpg
halal-cheese.jpg
honey.jpg
```

4. That's it! Images will load automatically.

### Option 2: Copy from Existing Bucket

If you already have images in `make-a05c3297-product-images`, you can:

1. Download them from that bucket
2. Upload to `menu-images` bucket with correct names

### Option 3: Use Unsplash

Download free high-quality images from [Unsplash.com](https://unsplash.com):

- Search for each item (e.g., "ribeye steak", "ground beef", "lamb chops")
- Click "Download free" button
- Save with the correct filename from the list above
- Upload to `menu-images` bucket

---

## 🎨 Image Requirements

- **Format**: JPG, PNG, or WebP
- **Size**: Under 10MB (recommend 200-500KB for fast loading)
- **Dimensions**: Recommend 800x600px or similar ratio
- **Quality**: High-quality, well-lit food photography

---

## 💰 Cart Fee Display - What Changed

### Before
- Service Fee (1%): $1.00

### After (on $100 order)
- Application Fee (3.9%): $4.20
  - Covers payment processing and platform fees

### Breakdown (Hidden from Customer)
```
Subtotal:            $100.00
├─ Stripe fee:       $3.20  (2.9% + $0.30)
├─ Platform fee:     $1.00  (1.0%)
└─ Total shown:      $4.20  (displayed as "Application Fee")
Tax:                 $8.75
Tip:                 $0.00
────────────────────
Grand Total:         $112.95
```

### What Customer Sees
```
Subtotal:            $100.00
Application Fee:     $4.20  (3.9%)
  ↳ Covers payment processing and platform fees
Tax:                 $8.75
────────────────────
Total:               $112.95
```

### Your Revenue (Unchanged)
- You still receive: $1.00 per $100 order
- Stripe takes: $3.20
- Merchant gets: $95.80

**The difference**: Customer now sees one combined "Application Fee" instead of separate service fee. Stripe's processing cost is hidden in the total percentage shown (3.9% instead of 1%).

---

## ✅ Status

- [x] Cart calculation updated
- [x] Fee display updated
- [x] Menu URLs updated to Supabase
- [x] Storage bucket created and set to PUBLIC
- [ ] **YOU: Upload 20 product images**

Once you upload the images, they'll appear immediately on your menu page!
