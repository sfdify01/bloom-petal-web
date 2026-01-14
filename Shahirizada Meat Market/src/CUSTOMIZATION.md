# 🎨 Customization Guide - Tabsy Restaurant Template

Complete guide to customizing the Tabsy restaurant website template for your clients.

## Table of Contents
1. [Quick Start](#quick-start)
2. [Branding](#branding)
3. [Content](#content)
4. [Menu Management](#menu-management)
5. [Design System](#design-system)
6. [Component Customization](#component-customization)
7. [Advanced Customization](#advanced-customization)

---

## Quick Start

### Creating a New Restaurant Site

1. **Duplicate the sample tenant folder:**
   ```bash
   cp -r data/sample data/your-restaurant-name
   ```

2. **Update the config loader:**
   ```typescript
   // hooks/useConfig.ts
   const TENANT = 'your-restaurant-name';
   fetch(`/data/${TENANT}/config.json`)
   ```

3. **Customize the three config files:**
   - `config.json` - Basic info & branding
   - `hours.json` - Operating hours
   - `menu.json` - Menu items

---

## Branding

### Logo

Replace the logo in two ways:

**Option 1: Use the first letter (current default)**
```typescript
// Navigation.tsx
<div className="w-8 h-8 rounded-full bg-brand text-white">
  {brandName.charAt(0)}
</div>
```

**Option 2: Use actual logo image**
```typescript
// Navigation.tsx
<img src={config.logo} alt={config.name} className="h-8" />
```

Update in `config.json`:
```json
{
  "logo": "/data/your-restaurant/logo.svg"
}
```

### Color Scheme

Colors are defined in `config.json` and applied throughout:

```json
{
  "theme": {
    "brand": "#D03A25",    // Primary brand color (buttons, accents)
    "accent": "#F1E6D0",   // Secondary accent color
    "bg": "#FFFFFF",       // Background color
    "text": "#1B1B1B"      // Primary text color
  }
}
```

**Where colors are used:**
- `brand` - Primary buttons, badges, highlights, navigation accents
- `accent` - Subtle backgrounds, hover states
- `bg` - Page background
- `text` - Body text

### Typography

Global typography is set in `/styles/globals.css`:

```css
h1 {
  font-size: var(--text-2xl);
  font-weight: var(--font-weight-medium);
}
```

To use custom fonts:

1. **Add to index.html:**
   ```html
   <link rel="preconnect" href="https://fonts.googleapis.com">
   <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;500;600&family=Inter:wght@400;500&display=swap" rel="stylesheet">
   ```

2. **Update globals.css:**
   ```css
   :root {
     --font-heading: 'Playfair Display', serif;
     --font-body: 'Inter', sans-serif;
   }
   
   h1, h2, h3, h4 {
     font-family: var(--font-heading);
   }
   
   body, p, button {
     font-family: var(--font-body);
   }
   ```

---

## Content

### Restaurant Information

Update in `config.json`:

```json
{
  "name": "Your Restaurant Name",
  "tagline": "Your catchy tagline here",
  "contact": {
    "phone": "+1 555-123-4567",
    "email": "hello@yourrestaurant.com"
  },
  "address": {
    "line1": "123 Main Street",
    "city": "Your City",
    "state": "ST",
    "zip": "12345",
    "coordinates": {
      "lat": 40.7128,
      "lng": -74.0060
    }
  }
}
```

**Get coordinates:**
1. Go to Google Maps
2. Right-click on your location
3. Click the coordinates to copy them

### SEO Settings

```json
{
  "seo": {
    "title": "Your Restaurant | Best Food in [City]",
    "description": "Experience amazing dining at Your Restaurant in [City]. Fresh ingredients, seasonal menu, warm atmosphere.",
    "keywords": "restaurant near me, best restaurant [city], [cuisine type] [city]"
  }
}
```

### Social Media

```json
{
  "social": {
    "instagram": "your_instagram_handle",
    "facebook": "your_facebook_page"
  }
}
```

### Announcement Bar

Update or remove:
```json
{
  "announcement": "🎉 New seasonal menu now available! Order online for pickup."
}
```

Set to `null` or empty string to hide.

---

## Menu Management

### Menu Structure

Each menu category has:
- **id** - Unique identifier
- **name** - Display name
- **description** - Category description
- **icon** - Emoji icon
- **items** - Array of menu items

### Adding Menu Items

```json
{
  "id": "item-slug",
  "name": "Item Name",
  "description": "Detailed description of the dish",
  "price": 14.99,
  "image": "search term for unsplash",
  "dietary": ["vegetarian", "gluten-free"],
  "popular": true,
  "addOns": ["Extra cheese +$2", "Add bacon +$3"]
}
```

### Dietary Options

Define available filters in `dietaryFilters`:

```json
{
  "dietaryFilters": [
    { "id": "vegetarian", "label": "Vegetarian", "icon": "🌱" },
    { "id": "vegan", "label": "Vegan", "icon": "🥬" },
    { "id": "gluten-free", "label": "Gluten-Free", "icon": "🌾" },
    { "id": "dairy-free", "label": "Dairy-Free", "icon": "🥛" },
    { "id": "spicy", "label": "Spicy", "icon": "🌶️" }
  ]
}
```

Then tag items with matching IDs.

### Using Real Images

Replace Unsplash placeholders with real images:

1. **Upload images to `/public/images/menu/`**

2. **Update menu items:**
   ```json
   {
     "image": "/images/menu/truffle-burger.jpg"
   }
   ```

3. **Update MenuGrid.tsx:**
   ```typescript
   <ImageWithFallback
     src={item.image.startsWith('http') 
       ? item.image 
       : item.image}
     alt={item.name}
   />
   ```

---

## Design System

### Border Radius

The template uses `rounded-2xl` (16px) for a modern, friendly look.

To adjust globally:
```css
/* styles/globals.css */
:root {
  --radius: 0.5rem; /* Change to 0.375rem for smaller, 1rem for larger */
}
```

### Spacing

Consistent spacing uses Tailwind's scale:
- Small gaps: `gap-2` (8px)
- Medium gaps: `gap-4` (16px)
- Large gaps: `gap-6` (24px)
- Section padding: `py-16` (64px)

### Shadows

- Cards: `shadow-sm`
- Hover: `shadow-md`
- Active: `shadow-lg`

---

## Component Customization

### Hero Section

Customize the hero in `components/HeroSection.tsx`:

**Change background overlay:**
```typescript
<div className="absolute inset-0 bg-gradient-to-b from-black/60 to-black/80" />
```

**Adjust hero height:**
```typescript
<div className="relative h-[60vh] min-h-[400px] max-h-[600px]">
```

**Change button layout:**
```typescript
<div className="flex gap-4">
  <Button>Primary CTA</Button>
  <Button variant="outline">Secondary CTA</Button>
</div>
```

### Navigation

**Add new nav items:**
```typescript
// components/Navigation.tsx
const navItems = [
  { label: 'Home', path: '/' },
  { label: 'Menu', path: '/menu' },
  { label: 'Reservations', path: '/reservations' }, // New
  { label: 'About', path: '/about' },
];
```

**Change logo style:**
```typescript
// From circle to square
<div className="w-10 h-10 rounded-lg"> // was rounded-full

// Add border
<div className="w-10 h-10 rounded-full border-2 border-white">
```

### Sticky Action Bar

**Customize actions:**
```typescript
// components/StickyActionBar.tsx
const actions = [
  { icon: ShoppingBag, label: 'Order', onClick: ... },
  { icon: Calendar, label: 'Reserve', onClick: ... }, // Changed
  { icon: Gift, label: 'Gift Cards', onClick: ... },   // New
];
```

### Reviews

**Add more reviews:**
```typescript
// components/ReviewCarousel.tsx
const reviews: Review[] = [
  {
    id: 1,
    name: 'Customer Name',
    rating: 5,
    text: 'Review text here',
    date: '1 week ago',
  },
  // Add more...
];
```

**Change carousel speed:**
```typescript
useEffect(() => {
  const interval = setInterval(() => {
    next();
  }, 5000); // Change from 5000ms to desired duration
  
  return () => clearInterval(interval);
}, []);
```

---

## Advanced Customization

### Adding New Pages

1. **Create page component:**
   ```typescript
   // pages/Reservations.tsx
   export const ReservationsPage = ({ config }) => {
     return (
       <div>
         <h1>Reservations</h1>
         {/* Content */}
       </div>
     );
   };
   ```

2. **Add route to App.tsx:**
   ```typescript
   const renderPage = () => {
     switch (currentPath) {
       case '/reservations':
         return <ReservationsPage config={config} />;
       // ...
     }
   };
   ```

3. **Update navigation:**
   ```typescript
   const navItems = [
     // ...
     { label: 'Reservations', path: '/reservations' },
   ];
   ```

### Custom Animations

Using Motion (Framer Motion):

```typescript
import { motion } from 'motion/react';

<motion.div
  initial={{ opacity: 0, y: 20 }}
  animate={{ opacity: 1, y: 0 }}
  transition={{ duration: 0.5 }}
>
  Content
</motion.div>
```

**Common animations:**
- Fade in: `initial={{ opacity: 0 }} animate={{ opacity: 1 }}`
- Slide up: `initial={{ y: 20 }} animate={{ y: 0 }}`
- Scale: `initial={{ scale: 0.9 }} animate={{ scale: 1 }}`
- Stagger: `transition={{ delay: index * 0.1 }}`

### Adding Features

**Gift Cards Page:**
1. Create `/pages/GiftCards.tsx`
2. Add route in `App.tsx`
3. Create purchase form
4. Integrate with payment processor

**Blog/News:**
1. Create `/pages/Blog.tsx`
2. Add blog posts to config or CMS
3. Create post detail pages
4. Add RSS feed

**Online Ordering Cart:**
1. Create cart context
2. Add to cart buttons
3. Build checkout flow
4. Integrate payment gateway

### Multi-Language Support

1. **Create language files:**
   ```json
   // locales/en.json
   {
     "nav.home": "Home",
     "nav.menu": "Menu",
     "hero.cta": "Order Now"
   }
   ```

2. **Add i18n hook:**
   ```typescript
   const useTranslation = (lang = 'en') => {
     const [translations, setTranslations] = useState({});
     
     useEffect(() => {
       fetch(`/locales/${lang}.json`)
         .then(r => r.json())
         .then(setTranslations);
     }, [lang]);
     
     return { t: (key) => translations[key] || key };
   };
   ```

3. **Use in components:**
   ```typescript
   const { t } = useTranslation();
   <button>{t('hero.cta')}</button>
   ```

### Dark Mode

1. **Add theme toggle:**
   ```typescript
   const [theme, setTheme] = useState('light');
   
   useEffect(() => {
     document.documentElement.classList.toggle('dark', theme === 'dark');
   }, [theme]);
   ```

2. **Use in styles:**
   ```typescript
   className="bg-white dark:bg-gray-900 text-gray-900 dark:text-white"
   ```

---

## Best Practices

### Performance
- Optimize images (WebP, proper sizes)
- Lazy load below-the-fold content
- Minimize bundle size
- Use code splitting

### Accessibility
- Maintain semantic HTML
- Add ARIA labels where needed
- Ensure keyboard navigation works
- Test with screen readers

### SEO
- Use descriptive page titles
- Add meta descriptions
- Include alt text on images
- Implement structured data

### Mobile-First
- Test on actual devices
- Ensure touch targets are ≥44px
- Optimize for slow connections
- Test in portrait and landscape

---

## Troubleshooting

**Images not loading:**
- Check file paths
- Verify images are in `/public/`
- Check console for errors

**Styles not applying:**
- Clear Tailwind cache
- Check for typos in class names
- Verify component imports

**Config not loading:**
- Check JSON syntax
- Verify file paths
- Check browser console

**Integrations not working:**
- Verify API keys
- Check CORS settings
- Test URLs directly

---

Need more help? Check the deployment guide or contact Tabsy support.
