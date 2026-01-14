# 🏗️ Technical Architecture - Tabsy Restaurant Template

Detailed technical documentation for developers working with the Tabsy restaurant website template.

---

## 📐 Architecture Overview

### Design Pattern
**Multi-Tenant SPA (Single Page Application)**

```
┌─────────────────────────────────────────┐
│           Browser Client                │
├─────────────────────────────────────────┤
│  App.tsx (Router & State Management)   │
├─────────────────────────────────────────┤
│  Pages Layer (6 pages)                  │
│  - Home, Menu, Order, About, etc.       │
├─────────────────────────────────────────┤
│  Components Layer (50+ components)      │
│  - Custom + shadcn/ui                   │
├─────────────────────────────────────────┤
│  Hooks & Utilities                      │
│  - useConfig, hours utils               │
├─────────────────────────────────────────┤
│  Configuration (JSON)                   │
│  - Tenant-specific data                 │
└─────────────────────────────────────────┘
```

### Data Flow

```
User Action
    ↓
Navigation Component
    ↓
App.tsx (Route Handler)
    ↓
Page Component
    ↓
Fetch/Use Config Data
    ↓
Render with Components
    ↓
Display to User
```

---

## 🗂️ File Organization

### Directory Structure Philosophy

```
/components       → Reusable UI components
  /ui            → shadcn/ui base components
  /figma         → System components
  /*.tsx         → Custom app components

/pages           → Route-level components
  /*.tsx         → One file per page

/hooks           → Custom React hooks
  /useConfig.ts  → Configuration loader

/utils           → Pure functions (no React)
  /hours.ts      → Time calculations

/data            → Static configuration
  /[tenant]/     → Tenant-specific data
    config.json
    hours.json
    menu.json

/styles          → Global styles
  globals.css    → Tailwind config & tokens
```

### Naming Conventions

- **Components:** PascalCase (`HeroSection.tsx`)
- **Hooks:** camelCase with 'use' prefix (`useConfig.ts`)
- **Utils:** camelCase (`hours.ts`)
- **Types:** PascalCase interfaces (`Config`, `MenuItem`)
- **Constants:** UPPER_SNAKE_CASE

---

## 🔧 Core Systems

### 1. Configuration System

**File:** `/hooks/useConfig.ts`

```typescript
// Loads configuration from JSON files
export const useConfig = () => {
  const [config, setConfig] = useState<Config | null>(null);
  const [hours, setHours] = useState<Hours | null>(null);
  const [menu, setMenu] = useState<MenuData | null>(null);

  // Fetches on mount
  useEffect(() => {
    fetch('/data/sample/config.json').then(...)
    fetch('/data/sample/hours.json').then(...)
    fetch('/supabase/seed/menu.json').then(...)
  }, []);

  return { config, hours, menu };
};
```

**Usage Pattern:**
```typescript
const Component = () => {
  const { config, hours, menu } = useConfig();
  
  if (!config) return <Loading />;
  
  return <div>{config.name}</div>;
};
```

**Multi-Tenant Extension:**
```typescript
const TENANT_ID = import.meta.env.VITE_TENANT_ID || 'sample';
fetch(`/data/${TENANT_ID}/config.json`)
```

### 2. Routing System

**File:** `/App.tsx`

**Implementation:** Hash-based client-side routing

```typescript
const [currentPath, setCurrentPath] = useState('/');

const handleNavigate = (path: string) => {
  setCurrentPath(path);
};

const renderPage = () => {
  switch (currentPath) {
    case '/': return <Home />;
    case '/menu': return <MenuPage />;
    // ...
  }
};
```

**Why Hash Routing?**
- No server configuration needed
- Works on any static host
- Simple implementation
- Sufficient for this use case

**Alternative:** React Router for advanced features

### 3. Theming System

**Dynamic Brand Colors:**

```typescript
// Applied via inline styles
style={{ backgroundColor: config.theme.brand }}

// Or conditional classes
className={`bg-white ${isActive ? 'border-brand' : ''}`}
```

**Design Tokens:**
Defined in `/styles/globals.css`:

```css
:root {
  --radius: 0.625rem;
  --font-weight-medium: 500;
  /* etc. */
}
```

**Tailwind Integration:**
```css
@theme inline {
  --radius-lg: var(--radius);
}
```

Used in components:
```tsx
<div className="rounded-2xl"> {/* Uses --radius */}
```

### 4. State Management

**Approach:** Local state + config context

```typescript
// App-level state
const [currentPath, setCurrentPath] = useState('/');

// Component-level state
const [isOpen, setIsOpen] = useState(false);

// Shared state via props
<Component config={config} onNavigate={handleNavigate} />
```

**No Global State Manager Needed:**
- Configuration is read-only
- Pages are independent
- No complex state interactions

**When to Add Redux/Zustand:**
- Shopping cart implementation
- User authentication
- Complex cross-component state

---

## 🎨 Component Architecture

### Component Patterns

#### 1. Presentational Components
Pure UI components with props:

```typescript
interface HeroBadgeProps {
  text: string;
  variant: 'primary' | 'secondary';
}

export const HeroBadge = ({ text, variant }: HeroBadgeProps) => {
  return <Badge variant={variant}>{text}</Badge>;
};
```

#### 2. Container Components
Manage state and logic:

```typescript
export const MenuGrid = ({ categories, brandColor }: Props) => {
  const [searchQuery, setSearchQuery] = useState('');
  const [selectedItem, setSelectedItem] = useState(null);
  
  const filteredItems = useMemo(() => 
    filterItems(searchQuery), 
    [searchQuery]
  );
  
  return <div>{/* Render */}</div>;
};
```

#### 3. Page Components
Route-level components:

```typescript
export const Home = ({ config, hours, menu, onNavigate }: Props) => {
  return (
    <div>
      <HeroSection {...heroProps} />
      <FeaturedMenu {...menuProps} />
      {/* More sections */}
    </div>
  );
};
```

### Component Communication

```
App.tsx
  ↓ (props)
Navigation ← → handleNavigate callback
  ↓ (props)
Page Component
  ↓ (props)
Child Components
```

---

## 🔄 Data Management

### Data Loading Strategy

```typescript
// 1. Load on app mount
useEffect(() => {
  fetch('/data/sample/config.json')
}, []);

// 2. Share via props
<Page config={config} />

// 3. Component uses data
const Page = ({ config }) => {
  return <div>{config.name}</div>;
};
```

### Data Types

```typescript
// TypeScript interfaces define structure
interface Config {
  name: string;
  theme: Theme;
  contact: Contact;
  // ...
}

// JSON files match interfaces
{
  "name": "Sample Bistro",
  "theme": { "brand": "#D03A25" }
}
```

### Data Validation

**Current:** Runtime checks
```typescript
if (!config) return <Loading />;
```

**Future:** Schema validation
```typescript
import { z } from 'zod';

const ConfigSchema = z.object({
  name: z.string(),
  theme: z.object({
    brand: z.string().regex(/^#[0-9A-F]{6}$/i)
  })
});

const config = ConfigSchema.parse(data);
```

---

## 🎭 Styling Architecture

### Tailwind CSS v4.0

**Utility-First Approach:**
```tsx
<div className="bg-white rounded-2xl p-6 shadow-sm">
```

**No Inline Styles Except:**
- Dynamic brand colors
- Calculated values
- Animation properties

**Custom Classes:**
Avoid creating custom classes. Use Tailwind utilities.

**Exception:** Complex animations
```css
@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}
```

### Responsive Design

**Mobile-First:**
```tsx
<div className="text-sm md:text-base lg:text-lg">
```

**Breakpoints:**
- `sm`: 640px
- `md`: 768px
- `lg`: 1024px
- `xl`: 1280px
- `2xl`: 1536px

**Common Pattern:**
```tsx
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3">
```

---

## ⚡ Performance Optimization

### Image Loading

```typescript
// Use ImageWithFallback component
<ImageWithFallback 
  src={imageUrl}
  alt={description}
  className="w-full h-full object-cover"
/>
```

**Features:**
- Automatic lazy loading
- Fallback on error
- Responsive images

### Code Splitting

**By Route:**
```typescript
// Each page is a separate component
// Bundler automatically splits by route
const renderPage = () => {
  switch (currentPath) {
    case '/menu': return <MenuPage />; // Separate chunk
  }
};
```

**Dynamic Imports (Advanced):**
```typescript
const MenuPage = lazy(() => import('./pages/Menu'));

<Suspense fallback={<Loading />}>
  <MenuPage />
</Suspense>
```

### Memoization

```typescript
// Expensive calculations
const filteredItems = useMemo(() => 
  items.filter(item => item.name.includes(search)),
  [items, search]
);

// Prevent re-renders
const MemoizedComponent = React.memo(Component);
```

### Bundle Size

**Current Strategy:**
- Minimal dependencies
- Tree-shaking enabled
- No unused imports

**Monitoring:**
```bash
npm run build -- --analyze
```

---

## 🔌 Integration Points

### POS Integration

```typescript
// config.json
{
  "integrations": {
    "ordering": {
      "type": "toast",
      "url": "https://order.toasttab.com/..."
    }
  }
}

// Component
<a href={config.integrations.ordering.url}>
  <Button>Order Now</Button>
</a>
```

**Supported Systems:**
- Toast (API available)
- Square (API available)
- Stripe Connect (Payments + transfers)
- Custom URLs

### Google Maps

```typescript
// Current: Placeholder
<div className="map-preview">Preview</div>

// Production: Embed
<iframe
  src={`https://www.google.com/maps/embed/v1/place?key=${API_KEY}&q=${lat},${lng}`}
  allowFullScreen
/>
```

### Email Service

```typescript
// Frontend form
const handleSubmit = async (email) => {
  await fetch('/api/subscribe', {
    method: 'POST',
    body: JSON.stringify({ email })
  });
};

// Backend (Vercel Serverless)
export default async function handler(req, res) {
  // Integrate with Mailchimp/SendGrid
}
```

---

## 🧪 Testing Strategy

### Recommended Testing Pyramid

```
                    E2E Tests (10%)
                 ↗
           Integration Tests (30%)
         ↗
    Unit Tests (60%)
```

### Unit Tests (Recommended)

```typescript
// Component test
import { render, screen } from '@testing-library/react';
import { HoursBadge } from './HoursBadge';

test('shows open when restaurant is open', () => {
  const hours = { /* mock data */ };
  render(<HoursBadge hours={hours} />);
  expect(screen.getByText('Open Now')).toBeInTheDocument();
});
```

### Integration Tests

```typescript
// Page test
test('home page renders all sections', () => {
  render(<Home config={mockConfig} hours={mockHours} menu={mockMenu} />);
  expect(screen.getByRole('heading', { name: /sample bistro/i })).toBeInTheDocument();
  expect(screen.getByText(/featured dishes/i)).toBeInTheDocument();
});
```

### E2E Tests (Playwright/Cypress)

```typescript
test('user can navigate to menu and search', async ({ page }) => {
  await page.goto('/');
  await page.click('text=Menu');
  await page.fill('[placeholder="Search menu"]', 'burger');
  await expect(page.locator('.menu-item')).toContainText('Burger');
});
```

---

## 🔒 Security Considerations

### Current Implementation

**Safe:**
- No backend (no server vulnerabilities)
- No user input stored
- External links use `rel="noopener noreferrer"`
- Forms don't process sensitive data

**Considerations:**
- API keys in environment variables
- Rate limiting on contact forms (backend)
- CORS for API calls
- HTTPS enforcement (hosting level)

### Future Additions

**When Adding Backend:**
- Input sanitization
- SQL injection prevention
- XSS protection
- CSRF tokens
- Authentication/authorization

---

## 📊 Performance Metrics

### Target Metrics

```
Lighthouse Scores:
- Performance: 95+
- Accessibility: 95+
- Best Practices: 95+
- SEO: 95+

Core Web Vitals:
- LCP (Largest Contentful Paint): < 2.5s
- FID (First Input Delay): < 100ms
- CLS (Cumulative Layout Shift): < 0.1
```

### Optimization Techniques

1. **Image Optimization**
   - WebP format
   - Proper sizing
   - Lazy loading
   - CDN delivery

2. **Code Optimization**
   - Tree shaking
   - Minification
   - Code splitting
   - Compression (gzip/brotli)

3. **Caching Strategy**
   - Static assets (1 year)
   - HTML (no cache)
   - API responses (configurable)

---

## 🔄 CI/CD Pipeline

### Recommended Workflow

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v2
      - run: npm ci
      - run: npm run build
      - run: npm run test
      - uses: vercel/action@v2
```

### Build Process

```bash
# 1. Install dependencies
npm ci

# 2. Run tests
npm run test

# 3. Build for production
npm run build

# 4. Deploy
npm run deploy
```

---

## 🚀 Deployment Architecture

### Static Hosting

```
CDN (Cloudflare/CloudFront)
    ↓
Static Files (HTML, JS, CSS, Images)
    ↓
Configuration (JSON files)
```

### Serverless Functions (Optional)

```
Client → API Gateway → Lambda/Vercel Functions
                           ↓
                    External Services
                    (Email, Payment, etc.)
```

---

## 📈 Scalability

### Current Scale
- **Tenants:** 1-10 (file-based config)
- **Traffic:** Low to medium
- **Data:** Static JSON

### Scaling to 100+ Tenants

```typescript
// Database-driven configuration
export const useConfig = (tenantId: string) => {
  const [config, setConfig] = useState(null);
  
  useEffect(() => {
    // Fetch from API instead of static file
    fetch(`/api/config/${tenantId}`)
      .then(r => r.json())
      .then(setConfig);
  }, [tenantId]);
  
  return config;
};
```

### Scaling to 1000+ Tenants

- Multi-region deployment
- Database replication
- CDN for assets
- Caching layer
- API rate limiting
- Monitoring & alerts

---

## 🔍 Debugging

### Development Tools

```typescript
// Console logging
console.log('Config loaded:', config);

// React DevTools
// Component tree inspection
// Props/state debugging

// Network tab
// Check API calls
// Verify JSON loading
```

### Common Issues

**Config not loading:**
```typescript
// Check browser console
fetch('/data/sample/config.json')
  .then(r => {
    console.log('Response status:', r.status);
    return r.json();
  })
  .then(console.log)
  .catch(console.error);
```

**Styles not applying:**
```bash
# Clear Tailwind cache
rm -rf node_modules/.cache

# Rebuild
npm run dev
```

---

## 📚 Additional Resources

### Code Examples
- See `/components/` for component patterns
- See `/pages/` for page structure
- See `/data/sample/` for configuration examples

### External Documentation
- [React Docs](https://react.dev)
- [Tailwind CSS](https://tailwindcss.com)
- [TypeScript](https://www.typescriptlang.org)
- [Motion](https://motion.dev)
- [shadcn/ui](https://ui.shadcn.com)

---

**Architecture designed for:**
- Simplicity
- Maintainability
- Scalability
- Performance
- Developer experience
