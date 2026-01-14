# Product Image Upload System

## Overview
The admin dashboard now supports uploading custom product images directly from the MenuManager interface. Product images are stored securely in Supabase Storage and served via signed URLs.

## Features

### ✅ Image Upload
- Upload custom product images from the admin dashboard
- Drag & drop or click to upload interface
- Real-time image preview
- File validation (image types only, max 10MB)
- Progress indicators during upload

### ✅ Image Management
- Replace existing images
- Remove images
- View image thumbnails in product list
- Visual badge indicating products with custom images

### ✅ Storage Architecture
- Secure private bucket: `make-a05c3297-product-images`
- Images stored with unique filenames: `{itemId}-{timestamp}.{ext}`
- Signed URLs valid for 1 year
- Automatic bucket initialization on server startup

## How to Use

### Uploading Product Images

1. **Navigate to Admin Dashboard**
   - Go to `/admin` and log in with password `changeme`
   - Click on the "Products" or "Menu Manager" section

2. **Edit a Product**
   - Click "Edit" on any existing product
   - Or create a new product with the "New Product" button

3. **Upload Image**
   - In the product editor modal, you'll see an "Product Image" section
   - Click the upload area or drag and drop an image
   - Supported formats: PNG, JPG, JPEG, GIF, WebP
   - Max size: 10MB
   - The image will upload automatically and show a preview

4. **Manage Images**
   - **Replace**: Click "Replace" button on the preview to upload a new image
   - **Remove**: Click the "X" button to remove the custom image
   - **Fallback**: Use the "Image Search Query" field for auto-generated images when no custom image is uploaded

5. **Save Changes**
   - Click "Save Product" to save your changes
   - The custom image URL is now stored with the product

### Visual Indicators

- **Product List**: Products with custom images show a thumbnail and "Custom Image" badge
- **Product Cards**: Custom images are displayed on the frontend menu/products pages

## Technical Details

### API Endpoints

**Upload Product Image** (Admin Only)
```
POST /make-server-a05c3297/admin/product/upload-image
Headers: Authorization, Cookie (admin session)
Body: FormData with 'file', 'filename', 'itemId'
Response: { success: true, url: string, path: string }
```

**Get Product Image URL**
```
GET /make-server-a05c3297/product/image/:path
Response: { success: true, url: string }
```

### Data Structure

Product items now support an `imageUrl` field:

```typescript
interface MenuItem {
  id: string;
  name: string;
  description: string;
  price: number;
  category: string;
  image?: string;         // Fallback search query
  imageUrl?: string;      // Custom uploaded image URL
  dietary: string[];
  popular?: boolean;
}
```

### Frontend Components

**Updated Components**:
- `/pages/admin/MenuManager.tsx` - Added image upload UI in ItemEditor
- `/lib/admin/api-client.ts` - Added `uploadProductImage()` method
- `/supabase/functions/server/index.tsx` - Added product image endpoints

### Image Rendering Priority

When displaying products, the system uses this priority:
1. **Custom Image** (`imageUrl`) - if uploaded via admin
2. **Fallback Image** (`image`) - uses Unsplash search query
3. **Default** - placeholder or empty state

## Security

- ✅ Upload endpoint requires admin authentication
- ✅ File type validation (images only)
- ✅ File size limits (10MB max)
- ✅ Private storage bucket (not publicly accessible)
- ✅ Signed URLs for secure access
- ✅ Session-based admin authentication

## Best Practices

1. **Image Optimization**
   - Compress images before uploading
   - Recommended size: 800x600px or larger
   - Use JPG for photos, PNG for graphics with transparency

2. **Naming**
   - Images are automatically named with `{itemId}-{timestamp}.{ext}`
   - No need to worry about naming conflicts

3. **Performance**
   - Images are cached by the browser
   - Signed URLs valid for 1 year minimize server requests

## Troubleshooting

**Upload fails with "Unauthorized"**
- Make sure you're logged into the admin dashboard
- Check if your session is still valid (refresh the page)

**Image doesn't show after upload**
- Check browser console for errors
- Verify the image was uploaded successfully
- Try refreshing the page

**Large file upload fails**
- Ensure image is under 10MB
- Compress the image before uploading

## Future Enhancements

Potential improvements:
- [ ] Bulk image upload
- [ ] Image cropping/editing in browser
- [ ] Multiple images per product (gallery)
- [ ] Image optimization on upload
- [ ] CDN integration for faster delivery
- [ ] Image search/library for reusing images
