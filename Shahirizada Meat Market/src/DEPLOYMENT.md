# 🚀 Deployment Guide - Tabsy Restaurant Template

This guide covers deploying the Tabsy restaurant website template for production use.

## Pre-Deployment Checklist

### 1. Configuration
- [ ] Update all tenant config files in `/data/[tenant]/`
- [ ] Replace "Sample Bistro" with actual restaurant name
- [ ] Add real contact information (phone, email, address)
- [ ] Set correct business hours
- [ ] Upload actual menu items and prices
- [ ] Configure POS/ordering integration URLs
- [ ] Add real social media handles
- [ ] Update SEO meta tags

### 2. Content
- [ ] Replace placeholder images with professional photos
- [ ] Add actual restaurant logo
- [ ] Write authentic brand story and about content
- [ ] Add real team member photos
- [ ] Create actual event listings
- [ ] Gather customer testimonials/reviews

### 3. Integrations
- [ ] Set up Google Maps API key
- [ ] Configure ordering system integration
- [ ] Set up reservation system integration
- [ ] Connect email newsletter service
- [ ] Set up analytics (Google Analytics, etc.)
- [ ] Configure contact form backend

### 4. SEO & Performance
- [ ] Add structured data (schema.org)
- [ ] Generate sitemap.xml
- [ ] Create robots.txt
- [ ] Add Open Graph images
- [ ] Optimize all images
- [ ] Set up 301 redirects if needed
- [ ] Configure custom domain

## Environment Setup

### Environment Variables
Create a `.env` file:

```env
# Google Maps API
VITE_GOOGLE_MAPS_API_KEY=your_api_key_here

# Analytics
VITE_GA_MEASUREMENT_ID=G-XXXXXXXXXX

# Email Service (e.g., SendGrid, Mailchimp)
VITE_EMAIL_SERVICE_KEY=your_key_here

# Tenant Configuration
VITE_TENANT_ID=sample
```

### Multi-Tenant Configuration
For multi-tenant deployments:

```typescript
// hooks/useConfig.ts
const tenantId = import.meta.env.VITE_TENANT_ID || 'sample';
fetch(`/data/${tenantId}/config.json`)
```

## Deployment Platforms

### Vercel (Recommended)

1. **Install Vercel CLI**
   ```bash
   npm i -g vercel
   ```

2. **Deploy**
   ```bash
   vercel --prod
   ```

3. **Configure**
   - Set environment variables in Vercel dashboard
   - Configure custom domain
   - Enable automatic deployments from Git

### Netlify

1. **Install Netlify CLI**
   ```bash
   npm i -g netlify-cli
   ```

2. **Build & Deploy**
   ```bash
   netlify deploy --prod
   ```

3. **Configure**
   - Add environment variables
   - Set up custom domain
   - Configure redirects in `netlify.toml`

### AWS Amplify

1. **Connect Repository**
   - Link GitHub/GitLab repository
   
2. **Configure Build**
   ```yaml
   version: 1
   frontend:
     phases:
       build:
         commands:
           - npm ci
           - npm run build
     artifacts:
       baseDirectory: dist
       files:
         - '**/*'
   ```

3. **Deploy**
   - Automatic deployments on push

## Google Maps Integration

Replace the placeholder in `MapCard.tsx`:

```typescript
const getEmbedUrl = () => {
  return `https://www.google.com/maps/embed/v1/place?key=${import.meta.env.VITE_GOOGLE_MAPS_API_KEY}&q=${address.coordinates.lat},${address.coordinates.lng}&zoom=15`;
};

// Uncomment the iframe:
<iframe
  src={getEmbedUrl()}
  width="100%"
  height="100%"
  style={{ border: 0 }}
  allowFullScreen
  loading="lazy"
  referrerPolicy="no-referrer-when-downgrade"
/>
```

## Email Newsletter Integration

### Mailchimp Example

```typescript
// components/NewsletterForm.tsx
const handleSubmit = async (e: React.FormEvent) => {
  e.preventDefault();
  
  const response = await fetch('/api/subscribe', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ email }),
  });
  
  if (response.ok) {
    setSubscribed(true);
  }
};
```

Backend API route (e.g., Vercel Serverless):
```typescript
// api/subscribe.ts
import mailchimp from '@mailchimp/mailchimp_marketing';

export default async function handler(req, res) {
  const { email } = req.body;
  
  mailchimp.setConfig({
    apiKey: process.env.MAILCHIMP_API_KEY,
    server: process.env.MAILCHIMP_SERVER_PREFIX,
  });
  
  try {
    await mailchimp.lists.addListMember(process.env.MAILCHIMP_LIST_ID, {
      email_address: email,
      status: 'subscribed',
    });
    
    res.status(200).json({ success: true });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
}
```

## Analytics Setup

Add to `App.tsx`:

```typescript
import { useEffect } from 'react';

useEffect(() => {
  // Google Analytics
  const script = document.createElement('script');
  script.src = `https://www.googletagmanager.com/gtag/js?id=${import.meta.env.VITE_GA_MEASUREMENT_ID}`;
  script.async = true;
  document.head.appendChild(script);
  
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', import.meta.env.VITE_GA_MEASUREMENT_ID);
}, []);

// Track page views
useEffect(() => {
  gtag('event', 'page_view', {
    page_path: currentPath,
  });
}, [currentPath]);
```

## Structured Data (SEO)

Add to page head or body:

```typescript
const structuredData = {
  "@context": "https://schema.org",
  "@type": "Restaurant",
  "name": config.name,
  "image": "https://yoursite.com/og-image.jpg",
  "description": config.tagline,
  "address": {
    "@type": "PostalAddress",
    "streetAddress": config.address.line1,
    "addressLocality": config.address.city,
    "addressRegion": config.address.state,
    "postalCode": config.address.zip
  },
  "telephone": config.contact.phone,
  "openingHoursSpecification": [
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],
      "opens": "11:00",
      "closes": "21:00"
    }
  ],
  "priceRange": "$$",
  "servesCuisine": "American",
  "acceptsReservations": true
};

// Add to page:
<script type="application/ld+json">
  {JSON.stringify(structuredData)}
</script>
```

## Performance Optimization

### Image Optimization
1. Use WebP format
2. Implement lazy loading (already included)
3. Set proper sizes and srcset
4. Use CDN for images

### Code Splitting
Already implemented via dynamic imports and route-based splitting.

### Caching Strategy
Configure in `vercel.json` or `netlify.toml`:

```json
{
  "headers": [
    {
      "source": "/static/(.*)",
      "headers": [
        {
          "key": "Cache-Control",
          "value": "public, max-age=31536000, immutable"
        }
      ]
    }
  ]
}
```

## Custom Domain Setup

1. **Purchase Domain** (e.g., from Namecheap, GoDaddy)

2. **Configure DNS**
   - Add A record pointing to hosting provider
   - Add CNAME for www subdomain
   
3. **Enable HTTPS**
   - Automatic with Vercel/Netlify
   - Use Let's Encrypt for custom setups

## Monitoring & Maintenance

### Performance Monitoring
- Google PageSpeed Insights
- Lighthouse CI
- Web Vitals monitoring

### Error Tracking
Consider integrating:
- Sentry
- LogRocket
- Rollbar

### Uptime Monitoring
- UptimeRobot
- Pingdom
- StatusCake

## Security

- [ ] Enable HTTPS/SSL
- [ ] Set security headers
- [ ] Sanitize form inputs
- [ ] Rate limit API endpoints
- [ ] Keep dependencies updated

## Post-Deployment

1. **Test Everything**
   - All navigation links
   - Forms submission
   - Mobile responsiveness
   - Cross-browser compatibility
   - External integrations

2. **Submit to Search Engines**
   - Google Search Console
   - Bing Webmaster Tools

3. **Set Up Local SEO**
   - Google Business Profile
   - Bing Places
   - Apple Maps

4. **Monitor**
   - Analytics dashboard
   - User feedback
   - Performance metrics

---

Need help? Contact Tabsy support team for deployment assistance.
