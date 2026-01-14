# 📦 Component Library - Tabsy Restaurant Template

Complete reference for all components in the Tabsy restaurant website template.

---

## Layout Components

### AnnouncementBar
**Location:** `/components/AnnouncementBar.tsx`

Displays a dismissible promotional banner at the top of the site.

**Props:**
```typescript
interface AnnouncementBarProps {
  message: string;       // Announcement text
  brandColor: string;    // Background color
}
```

**Usage:**
```tsx
<AnnouncementBar 
  message="🎉 New menu now available!" 
  brandColor="#D03A25" 
/>
```

**Features:**
- Dismissible with X button
- Full-width responsive
- Brand color themed
- Persistent until dismissed

---

### Navigation
**Location:** `/components/Navigation.tsx`

Main site navigation with mobile responsive menu.

**Props:**
```typescript
interface NavigationProps {
  brandName: string;
  brandColor: string;
  phone: string;
  onNavigate: (path: string) => void;
  currentPath: string;
}
```

**Usage:**
```tsx
<Navigation
  brandName="Sample Bistro"
  brandColor="#D03A25"
  phone="+1 312-555-1234"
  onNavigate={handleNavigate}
  currentPath={currentPath}
/>
```

**Features:**
- Sticky header
- Mobile hamburger menu
- Active page indicator
- CTA buttons (Call, Order Now)
- Smooth transitions

---

### StickyActionBar
**Location:** `/components/StickyActionBar.tsx`

Mobile-only bottom navigation with quick actions.

**Props:**
```typescript
interface StickyActionBarProps {
  brandColor: string;
  phone: string;
  address: Address;
  onNavigate: (path: string) => void;
}
```

**Usage:**
```tsx
<StickyActionBar
  brandColor="#D03A25"
  phone="+1 312-555-1234"
  address={config.address}
  onNavigate={handleNavigate}
/>
```

**Features:**
- Fixed to bottom on mobile only
- 4 quick actions (Order, Call, Directions, Menu)
- One-tap actions
- Brand color accents

---

### FooterCompact
**Location:** `/components/FooterCompact.tsx`

Site footer with links, contact info, and social media.

**Props:**
```typescript
interface FooterCompactProps {
  config: Config;
  onNavigate: (path: string) => void;
}
```

**Usage:**
```tsx
<FooterCompact 
  config={config} 
  onNavigate={handleNavigate} 
/>
```

**Features:**
- 4-column responsive grid
- Quick links
- Contact information
- Social media icons
- Copyright notice

---

## Hero & Featured Components

### HeroSection
**Location:** `/components/HeroSection.tsx`

Full-screen hero section with background image and CTAs.

**Props:**
```typescript
interface HeroSectionProps {
  brandName: string;
  tagline: string;
  brandColor: string;
  heroImage: string;
  onOrderClick: () => void;
  onReserveClick: () => void;
}
```

**Usage:**
```tsx
<HeroSection
  brandName="Sample Bistro"
  tagline="Farm-to-table dining"
  brandColor="#D03A25"
  heroImage="https://..."
  onOrderClick={() => navigate('/order')}
  onReserveClick={() => window.open('...')}
/>
```

**Features:**
- Responsive height (70vh, min 500px, max 700px)
- Background image with overlay
- Animated entrance
- Dual CTAs
- Scroll indicator

---

### HoursBadge
**Location:** `/components/HoursBadge.tsx`

Displays current open/closed status and hours.

**Props:**
```typescript
interface HoursBadgeProps {
  hours: Hours | null;
  variant?: 'inline' | 'card';
  brandColor?: string;
}
```

**Usage:**
```tsx
<HoursBadge 
  hours={hours} 
  variant="card" 
  brandColor="#D03A25" 
/>
```

**Features:**
- Real-time open/closed indicator
- Today's hours display
- Two variants (inline, card)
- Timezone aware

---

## Menu Components

### MenuGrid
**Location:** `/components/MenuGrid.tsx`

Complete menu display with search, filters, and categories.

**Props:**
```typescript
interface MenuGridProps {
  categories: MenuCategory[];
  dietaryFilters: DietaryFilter[];
  brandColor: string;
}
```

**Usage:**
```tsx
<MenuGrid
  categories={menu.categories}
  dietaryFilters={menu.dietaryFilters}
  brandColor="#D03A25"
/>
```

**Features:**
- Category tabs
- Search functionality
- Dietary filters
- Item cards with images
- Popular items highlighting
- Responsive grid layout
- Item modal on click

---

### MenuItemModal
**Location:** `/components/MenuItemModal.tsx`

Detailed view for individual menu items.

**Props:**
```typescript
interface MenuItemModalProps {
  item: MenuItem;
  brandColor: string;
  dietaryFilters: DietaryFilter[];
  onClose: () => void;
}
```

**Usage:**
```tsx
<MenuItemModal
  item={selectedItem}
  brandColor="#D03A25"
  dietaryFilters={dietaryFilters}
  onClose={() => setSelectedItem(null)}
/>
```

**Features:**
- Full-size item image
- Complete description
- Dietary badges
- Add-ons list
- Price display
- Add to order CTA

---

## Social & Engagement Components

### ReviewCarousel
**Location:** `/components/ReviewCarousel.tsx`

Customer testimonials carousel.

**Props:**
```typescript
interface ReviewCarouselProps {
  brandColor: string;
}
```

**Usage:**
```tsx
<ReviewCarousel brandColor="#D03A25" />
```

**Features:**
- Auto-rotating carousel
- Manual navigation
- Dot indicators
- Smooth transitions
- Star ratings
- Customer names and dates

**Customization:**
Edit the `reviews` array inside the component:
```typescript
const reviews: Review[] = [
  {
    id: 1,
    name: 'Customer Name',
    rating: 5,
    text: 'Review text...',
    date: '2 weeks ago',
  },
];
```

---

### SocialGrid
**Location:** `/components/SocialGrid.tsx`

Instagram-style photo grid with social links.

**Props:**
```typescript
interface SocialGridProps {
  instagram?: string;
  facebook?: string;
  brandColor: string;
}
```

**Usage:**
```tsx
<SocialGrid
  instagram="samplebistro"
  facebook="samplebistro"
  brandColor="#D03A25"
/>
```

**Features:**
- 2x3 grid (mobile) / 3x2 (desktop)
- Hover effects with like counts
- Social media links
- Image zoom on hover

---

### NewsletterForm
**Location:** `/components/NewsletterForm.tsx`

Email newsletter signup form.

**Props:**
```typescript
interface NewsletterFormProps {
  brandColor: string;
  brandName: string;
}
```

**Usage:**
```tsx
<NewsletterForm
  brandColor="#D03A25"
  brandName="Sample Bistro"
/>
```

**Features:**
- Email input with validation
- Submit button
- Success message
- Brand color themed
- Privacy notice

**Integration:**
Update `handleSubmit` to connect with your email service (Mailchimp, SendGrid, etc.)

---

## Utility Components

### MapCard
**Location:** `/components/MapCard.tsx`

Location display with map and directions link.

**Props:**
```typescript
interface MapCardProps {
  address: Address;
  brandColor: string;
}
```

**Usage:**
```tsx
<MapCard 
  address={config.address} 
  brandColor="#D03A25" 
/>
```

**Features:**
- Map preview/embed
- Full address display
- Directions button
- Google Maps integration ready

**Production Setup:**
Uncomment the iframe and add your Google Maps API key in the component.

---

## shadcn/ui Components

The template includes all shadcn/ui components. Here are the most commonly used:

### Button
```tsx
import { Button } from './components/ui/button';

<Button variant="default">Click me</Button>
<Button variant="outline">Outline</Button>
<Button variant="ghost">Ghost</Button>
<Button size="sm">Small</Button>
<Button size="lg">Large</Button>
```

### Card
```tsx
import { Card, CardHeader, CardTitle, CardContent } from './components/ui/card';

<Card>
  <CardHeader>
    <CardTitle>Title</CardTitle>
  </CardHeader>
  <CardContent>
    Content here
  </CardContent>
</Card>
```

### Badge
```tsx
import { Badge } from './components/ui/badge';

<Badge>Default</Badge>
<Badge variant="secondary">Secondary</Badge>
<Badge variant="outline">Outline</Badge>
```

### Input
```tsx
import { Input } from './components/ui/input';

<Input type="text" placeholder="Enter text" />
<Input type="email" placeholder="Email" />
```

### Tabs
```tsx
import { Tabs, TabsList, TabsTrigger, TabsContent } from './components/ui/tabs';

<Tabs defaultValue="tab1">
  <TabsList>
    <TabsTrigger value="tab1">Tab 1</TabsTrigger>
    <TabsTrigger value="tab2">Tab 2</TabsTrigger>
  </TabsList>
  <TabsContent value="tab1">Content 1</TabsContent>
  <TabsContent value="tab2">Content 2</TabsContent>
</Tabs>
```

### Dialog
```tsx
import { Dialog, DialogContent, DialogHeader, DialogTitle } from './components/ui/dialog';

<Dialog open={isOpen} onOpenChange={setIsOpen}>
  <DialogContent>
    <DialogHeader>
      <DialogTitle>Title</DialogTitle>
    </DialogHeader>
    <p>Dialog content</p>
  </DialogContent>
</Dialog>
```

---

## Custom Hooks

### useConfig
**Location:** `/hooks/useConfig.ts`

Loads and manages tenant configuration.

**Usage:**
```typescript
import { useConfig } from './hooks/useConfig';

function MyComponent() {
  const { config, hours, menu } = useConfig();
  
  if (!config) return <div>Loading...</div>;
  
  return <div>{config.name}</div>;
}
```

**Returns:**
```typescript
{
  config: Config | null,  // Restaurant configuration
  hours: Hours | null,    // Operating hours
  menu: MenuData | null   // Menu data
}
```

---

## Utility Functions

### Hours Utilities
**Location:** `/utils/hours.ts`

```typescript
import { isOpenNow, getTodayHours, getFormattedPhone } from './utils/hours';

// Check if restaurant is currently open
const open = isOpenNow(hours); // boolean

// Get today's hours as formatted string
const todayHours = getTodayHours(hours); // "11:00 AM - 9:00 PM"

// Format phone number
const formatted = getFormattedPhone("+13125551234"); // "(312) 555-1234"
```

---

## Animation Examples

Using Motion (Framer Motion):

### Fade In
```tsx
<motion.div
  initial={{ opacity: 0 }}
  animate={{ opacity: 1 }}
  transition={{ duration: 0.5 }}
>
  Content
</motion.div>
```

### Slide Up
```tsx
<motion.div
  initial={{ opacity: 0, y: 20 }}
  animate={{ opacity: 1, y: 0 }}
  transition={{ duration: 0.5 }}
>
  Content
</motion.div>
```

### Stagger Children
```tsx
{items.map((item, index) => (
  <motion.div
    key={item.id}
    initial={{ opacity: 0, y: 20 }}
    animate={{ opacity: 1, y: 0 }}
    transition={{ delay: index * 0.1 }}
  >
    {item.name}
  </motion.div>
))}
```

### On View
```tsx
<motion.div
  initial={{ opacity: 0, y: 20 }}
  whileInView={{ opacity: 1, y: 0 }}
  viewport={{ once: true }}
  transition={{ duration: 0.5 }}
>
  Content
</motion.div>
```

---

## Icons

Using Lucide React:

```tsx
import { 
  Menu, X, Phone, Mail, MapPin, 
  Calendar, ShoppingBag, Star, Heart,
  Instagram, Facebook, ArrowRight,
  Clock, Utensils, Navigation
} from 'lucide-react';

<Phone className="w-5 h-5" />
<Star className="w-5 h-5 fill-current" />
```

**Common sizes:**
- `w-4 h-4` - Small (16px)
- `w-5 h-5` - Default (20px)
- `w-6 h-6` - Large (24px)
- `w-8 h-8` - Extra large (32px)

---

## Best Practices

### Component Organization
- Keep components focused and single-purpose
- Use TypeScript interfaces for props
- Include JSDoc comments for complex components
- Extract reusable logic to custom hooks

### Styling
- Use Tailwind utility classes
- Avoid inline styles except for dynamic colors
- Use consistent spacing (gap-2, gap-4, gap-6)
- Maintain 2xl border radius for brand consistency

### Performance
- Lazy load images with ImageWithFallback
- Use React.memo for expensive components
- Avoid unnecessary re-renders
- Optimize images (WebP, proper sizes)

### Accessibility
- Include ARIA labels on interactive elements
- Maintain focus states
- Use semantic HTML
- Test keyboard navigation

---

## Creating Custom Components

Example template:

```typescript
// components/MyComponent.tsx
import { motion } from 'motion/react';

interface MyComponentProps {
  title: string;
  brandColor: string;
  onAction?: () => void;
}

export const MyComponent = ({ 
  title, 
  brandColor, 
  onAction 
}: MyComponentProps) => {
  return (
    <motion.div
      initial={{ opacity: 0 }}
      animate={{ opacity: 1 }}
      className="rounded-2xl p-6 bg-white shadow-sm"
    >
      <h3 className="mb-4">{title}</h3>
      <button
        onClick={onAction}
        className="px-4 py-2 rounded-2xl text-white"
        style={{ backgroundColor: brandColor }}
      >
        Action
      </button>
    </motion.div>
  );
};
```

---

For more information, see CUSTOMIZATION.md and README.md.
