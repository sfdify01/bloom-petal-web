# Blog Image Storage System

## Overview

The blog image storage system automatically uploads blog post images to Supabase Storage and serves them via signed URLs. This ensures images are permanently hosted in your own database rather than relying on external services.

## Architecture

### Components

1. **Server Infrastructure** (`/supabase/functions/server/index.tsx`)
   - Creates and manages the `make-a05c3297-blog-images` storage bucket
   - Provides upload endpoint: `/make-server-a05c3297/blog/upload-image`
   - Provides signed URL endpoint: `/make-server-a05c3297/blog/image/:path`

2. **Upload Utilities** (`/lib/blog-images.ts`)
   - `uploadBlogImage(file, filename)` - Upload any file/blob
   - `uploadFigmaAsset(assetPath, filename)` - Upload figma:asset images
   - `getBlogImageUrl(path)` - Get signed URL for stored images

3. **Auto-Upload Component** (`/components/AutoUploadKazanImage.tsx`)
   - Automatically uploads the Kazan Kebab image on app load
   - Stores URL in localStorage for persistence
   - Emits events when upload completes

4. **Admin Page** (`/pages/UploadBlogImages.tsx`)
   - Visual interface for uploading blog images
   - Shows preview and upload status
   - Displays signed URLs for use in configuration

## Current Implementation

### Kazan Kebab Image

The beautiful Kazan Kebab image (`figma:asset/c14dec2d5a19e922af70064320b84895029133d4.png`) is:

1. **Auto-uploaded** on first app load via `<AutoUploadKazanImage />` component
2. **Stored** in Supabase Storage bucket `make-a05c3297-blog-images`
3. **Referenced** in blog configuration files:
   - `/hooks/useConfig.ts`
   - `/data/sample/blog.json`

### Blog Post Entry

```typescript
{
  id: "kazan-kebab",
  slug: "kazan-kebab",
  title: "Secrets to Make Delicious Kazan Kebab",
  subtitle: "Rich and flavorful slow-cooked beef perfection",
  category: "Recipe",
  author: "Chef Adil",
  date: "2025-01-22",
  image: "figma:asset/c14dec2d5a19e922af70064320b84895029133d4.png", // Will be auto-uploaded
  excerpt: "Rich, flavorful, and cooked to perfection..."
}
```

## How It Works

### Automatic Upload Flow

1. App loads and renders `<AutoUploadKazanImage />` component
2. Component checks localStorage for existing URL
3. If not found, fetches the figma:asset as a blob
4. Uploads blob to server endpoint
5. Server stores in Supabase Storage bucket
6. Server returns signed URL (valid for 1 year)
7. URL is cached in localStorage
8. Custom event dispatched for other components

### Manual Upload Flow

1. Navigate to `/upload-blog-images`
2. View preview of image
3. Click "Upload to Supabase Storage"
4. Copy generated signed URL
5. Update blog configuration with URL

## Storage Bucket Configuration

- **Name**: `make-a05c3297-blog-images`
- **Access**: Private (requires signed URLs)
- **File Size Limit**: 10MB per file
- **Signed URL Duration**: 1 year (31,536,000 seconds)

## API Endpoints

### POST `/make-server-a05c3297/blog/upload-image`

Upload a new blog image.

**Request:**
```
FormData {
  file: File | Blob
  filename: string
}
```

**Response:**
```json
{
  "success": true,
  "url": "https://...supabase.co/storage/.../signed-url",
  "path": "timestamp-filename.png"
}
```

### GET `/make-server-a05c3297/blog/image/:path`

Get signed URL for existing image.

**Response:**
```json
{
  "success": true,
  "url": "https://...supabase.co/storage/.../signed-url"
}
```

## Adding New Blog Images

### Method 1: Auto-Upload Component

Create a new auto-upload component for your image:

```typescript
import { useEffect } from 'react';
import myImage from "figma:asset/hash.png";
import { uploadFigmaAsset } from '../lib/blog-images';

export function AutoUploadMyImage() {
  useEffect(() => {
    const uploadImage = async () => {
      const url = await uploadFigmaAsset(myImage, 'my-image.png');
      localStorage.setItem('my-image-url', url);
      console.log('Uploaded:', url);
    };
    
    if (!localStorage.getItem('my-image-url')) {
      uploadImage();
    }
  }, []);
  
  return null;
}
```

Add to App.tsx:
```typescript
<AutoUploadMyImage />
```

### Method 2: Admin Page

1. Add image to `/pages/UploadBlogImages.tsx`
2. Navigate to `/upload-blog-images`
3. Click upload button
4. Copy URL and update blog configuration

### Method 3: Programmatic Upload

```typescript
import { uploadBlogImage } from './lib/blog-images';

// From file input
const file = event.target.files[0];
const url = await uploadBlogImage(file, 'my-image.png');

// From blob
const blob = await fetch(imageUrl).then(r => r.blob());
const url = await uploadBlogImage(blob, 'my-image.png');
```

## Benefits

1. **Self-Hosted**: Images stored in your own Supabase instance
2. **Permanent**: No dependency on external image services
3. **Secure**: Private buckets with signed URLs
4. **Automatic**: Auto-upload on app load
5. **Cached**: URLs stored in localStorage for performance
6. **Long-Lived**: Signed URLs valid for 1 year

## Monitoring

Check browser console for upload status:

```
[AutoUpload] Uploading Kazan Kebab image to Supabase Storage...
[AutoUpload] Upload successful! URL: https://...
```

## Troubleshooting

### Image Not Loading

1. Check browser console for upload errors
2. Verify Supabase Storage bucket exists
3. Check localStorage for cached URL
4. Try manual upload via `/upload-blog-images`

### Upload Fails

1. Check server logs for errors
2. Verify SUPABASE_SERVICE_ROLE_KEY is set
3. Check file size (max 10MB)
4. Verify internet connection

### Signed URL Expired

Signed URLs are valid for 1 year. If expired:
1. Navigate to `/upload-blog-images`
2. Re-upload the image
3. Copy new signed URL
4. Update blog configuration

## Future Enhancements

- [ ] Automatic signed URL refresh
- [ ] Image optimization/compression
- [ ] Multiple image sizes (thumbnails)
- [ ] Admin dashboard for all blog images
- [ ] Batch upload interface
- [ ] Image CDN integration
