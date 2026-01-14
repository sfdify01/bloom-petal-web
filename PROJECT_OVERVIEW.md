# Shahirizada Meat Market - Repository Overview

## Project Purpose & Domain

**What It Is:**
This is a modern, production-ready **web application for Shahirizada Fresh Market** — a Halal meat market and grocery store located in Naperville, Illinois. It's built as a white-label, multi-tenant restaurant/food business website template that can be customized for different food establishments.

**Key Purpose:**
- Online presence for halal meat market (never-frozen, freshly cut daily)
- Native online ordering system with pickup and delivery capabilities
- Customer account management with loyalty rewards
- Blog/content management for recipes and store information
- Admin dashboard for managing products, orders, and inventory
- Mobile-first e-commerce experience

**Business Domain:**
- Halal food retail and e-commerce
- Restaurant/food service online ordering
- Customer engagement and loyalty programs
- Multi-channel fulfillment (pickup, delivery via DoorDash)

---

## Tech Stack

### Frontend Framework
- React 18.3.1 with TypeScript
- Vite 6.3.5 (build tool and dev server, port 3000)
- React DOM 18.3.1

### UI & Styling
- Tailwind CSS v4.0 (utility-first styling)
- shadcn/ui (50+ components including Radix UI primitives)
- Lucide React (icons library)
- Motion (animations, formerly Framer Motion)
- Sonner (toast notifications)

### Component Libraries
- 40+ shadcn/ui components (accordion, alert dialog, dialog, dropdown, popover, select, tabs, etc.)
- Radix UI primitives for accessible components
- Embla Carousel (carousel functionality)
- react-resizable-panels
- react-hook-form (form validation)
- react-day-picker (date selection)
- cmdk (command palette)

### Backend & Data
- Supabase (@supabase/supabase-js v2, @jsr/supabase__supabase-js v2.49.8)
- Hono (lightweight web framework for serverless functions)
- TypeScript for type safety
- Zod (schema validation)
- class-variance-authority (component styling patterns)

### Development & Build
- Vite with React SWC plugin (@vitejs/plugin-react-swc)
- npm for package management
- TypeScript strict mode
- ES2020+ target compilation

---

## Project Structure

```
/src
├── App.tsx                           # Main app router and state management
├── main.tsx                          # React entry point
├── index.css                         # Global styles
│
├── /pages (32+ pages)               # Route-level components
│   ├── Home.tsx                     # Homepage with hero, menu, reviews
│   ├── Menu.tsx                     # Menu display page
│   ├── About.tsx                    # About page with story/team
│   ├── Contact.tsx                  # Contact page with map/form
│   ├── Events.tsx                   # Events & catering page
│   ├── Blog.tsx                     # Blog listing
│   ├── BlogPost.tsx                 # Individual blog post
│   ├── Account.tsx                  # User account dashboard
│   ├── AccountOrders.tsx            # Order history
│   ├── AccountOrderDetail.tsx       # Order details
│   ├── AccountRewards.tsx           # Loyalty rewards page
│   ├── AccountReferrals.tsx         # Referral program
│   ├── Login.tsx                    # Authentication
│   ├── Verify.tsx                   # Email verification
│   ├── Cart.tsx                     # Shopping cart
│   ├── Confirmation.tsx             # Order confirmation
│   ├── Status.tsx                   # Order status tracking
│   ├── TrackOrder.tsx               # Live order tracking
│   ├── Loyalty.tsx                  # Loyalty info
│   ├── Admin.tsx                    # Admin dashboard
│   ├── AdminSimple.tsx              # Admin UI
│   ├── AdminHealth.tsx              # Admin health check
│   ├── AdminDebug.tsx               # Debug tools
│   ├── MigrateBlogPosts.tsx         # Data migration tool
│   ├── MigrateMenu.tsx              # Menu migration tool
│   ├── UniversalMenuDemo.tsx        # Demo/test page
│   ├── OrderingFlowDemo.tsx         # Demo/test page
│   ├── TestAdminConnection.tsx      # Connection testing
│   └── UploadBlogImages.tsx         # Image upload utility
│
├── /components (50+ components)    # Reusable UI components
│   ├── /ui                          # shadcn/ui base components (40+)
│   ├── /figma                       # System components from Figma
│   ├── /blog                        # Blog-related components
│   ├── /cart                        # Cart-related components
│   ├── /checkout                    # Checkout flow components
│   ├── /contact                     # Contact form components
│   ├── /fees                        # Fee display components
│   ├── /loyalty                     # Loyalty program UI
│   ├── /menu                        # Menu display components
│   ├── /ordering                    # Ordering workflow components
│   ├── /social                      # Social media components
│   ├── /status                      # Status tracking UI
│   ├── AnnouncementBar.tsx          # Top announcement banner
│   ├── Navigation.tsx               # Header navigation
│   ├── NavigationWithAccount.tsx    # Nav with account menu
│   ├── HeroSection.tsx              # Hero banner
│   ├── HoursBadge.tsx               # Hours display
│   ├── MenuGrid.tsx                 # Menu item grid
│   ├── MenuItemModal.tsx            # Item detail modal (complex)
│   ├── ReviewCarousel.tsx           # Reviews slider
│   ├── SocialGrid.tsx               # Social media grid
│   ├── MapCard.tsx                  # Location map embed
│   ├── CartSheet.tsx                # Mobile cart drawer
│   ├── OptionPicker.tsx             # Item modifiers/options
│   ├── NewsletterForm.tsx           # Email signup
│   ├── SubscribeForm.tsx            # Alternative subscribe form
│   ├── FooterCompact.tsx            # Footer section
│   ├── StickyActionBar.tsx          # Fixed action bar
│   ├── BrandLogo.tsx                # Logo component
│   └── AutoUploadKazanImage.tsx     # Auto image upload utility
│
├── /hooks                           # Custom React hooks
│   └── useConfig.ts                 # Configuration loader from JSON
│
├── /lib                             # Core utilities and services
│   ├── /admin                       # Admin-specific utilities
│   │   └── api-client.ts            # Admin API client
│   ├── /auth                        # Authentication system
│   │   ├── AuthContext.tsx          # Auth context provider
│   │   ├── client.ts                # Auth client (Supabase)
│   │   ├── store.ts                 # Auth state store
│   │   └── types.ts                 # Auth type definitions
│   ├── /cart                        # Shopping cart logic
│   │   └── useCart.ts               # Cart state management
│   ├── /loyalty                     # Loyalty program logic
│   │   ├── client.ts                # Loyalty API client
│   │   ├── store.ts                 # Loyalty state
│   │   └── types.ts                 # Loyalty types
│   ├── /menu                        # Menu utilities
│   │   ├── categories.ts            # Category management
│   │   ├── filters.ts               # Menu filtering logic
│   │   ├── search.ts                # Menu search
│   │   └── pricing.ts               # Price unit handling
│   ├── /courier                     # Delivery integrations
│   │   ├── doordash.ts              # DoorDash API
│   │   └── uber.ts                  # Uber Eats API
│   ├── /config                      # Configuration utilities
│   │   └── delivery.ts              # Delivery zones config
│   ├── /instagram                   # Instagram feed integration
│   ├── /pos                         # POS system integrations
│   ├── /utils                       # Utility functions
│   ├── api-client.ts                # Main API client
│   ├── blog.ts                      # Blog utilities
│   ├── blog-images.ts               # Blog image handling
│   ├── cart.ts                      # Cart utilities
│   ├── config.ts                    # Config loader
│   ├── db.ts                        # Local storage database
│   ├── eta.ts                       # ETA calculations
│   ├── markdown.ts                  # Markdown parsing
│   ├── mock-api.ts                  # Development mock API
│   ├── pricing.ts                   # Price calculations
│   ├── recommendations.ts           # AI recommendations
│   ├── seo.ts                       # SEO utilities
│   ├── state.ts                     # Global state management
│   ├── tenant.ts                    # Multi-tenant utilities
│   ├── types.ts                     # TypeScript type definitions
│   └── validation.ts                # Input validation (Zod)
│
├── /styles                          # Global styles
│   └── globals.css                  # Tailwind config + design tokens
│
├── /data                            # Configuration files
│   ├── /sample                      # Sample/default configuration
│   │   ├── config.json              # Restaurant info, branding, integrations
│   │   ├── hours.json               # Operating hours
│   │   ├── menu.json                # Menu items and categories
│   │   ├── blog.json                # Blog posts
│   │   └── logo.png                 # Restaurant logo
│   ├── /demo                        # Demo data
│   └── delivery-zones.json          # Delivery area configuration
│
├── /public                          # Static assets
│
└── /guidelines                      # Documentation
    └── Guidelines.md                # Style and code guidelines
```

---

## Key Features & Functionality

### Core E-Commerce Features

**1. Shopping Cart**
- Add/remove items with quantity management
- Real-time subtotal calculation
- Persistent cart (localStorage)
- Mobile-optimized cart sheet (slide from bottom)
- Full cart page with item management

**2. Product Menu System**
- Browse products by category
- Real-time search across menu
- Dietary filters (Vegetarian, Vegan, Gluten-Free)
- Item detail modals with images, descriptions, options
- Price unit handling (per lb, per item, per dozen, etc.)
- "Popular" item badges
- Staggered animations for grid items

**3. Checkout Flow**
- Fulfillment selection (Pickup vs Delivery)
- Delivery address form with distance validation
- Time picker (ASAP or scheduled)
- Contact information collection
- Tip selector (preset percentages + custom)
- Mock Stripe payment form
- Order summary with fee breakdown (subtotal, delivery, tax, tip)
- Form validation and error handling

### Order Management

**4. Order Tracking & Status**
- Real-time order status updates
- Visual timeline with progress indicators (Placed → Confirmed → Preparing → Ready → Delivered)
- ETA display and countdown
- Live delivery tracking with map (ready for Google Maps)
- Different timelines for pickup vs delivery
- Order history in account dashboard
- Order detail pages with item breakdown

**5. Order Confirmation**
- Success messaging with order ID
- Estimated time display
- Email confirmation (mock ready for real email service)

### Customer Accounts

**6. User Authentication**
- Email/password authentication (Supabase)
- Phone number verification
- Account creation and login
- Session management with cookies
- Account dashboard with profile info

**7. Loyalty & Rewards Program**
- Points/stars earned per dollar spent (configurable)
- Reward tier thresholds
- Referral program with link sharing
- Rewards balance display
- Redeemable rewards listing
- Points history and earning breakdown

### Content & Engagement

**8. Blog System**
- Blog post listing with pagination
- Individual blog post pages with images
- Auto image upload from Instagram
- Blog post search and filtering
- Deduplication system for blog posts
- Related posts recommendation
- Markdown support for content

**9. Instagram Integration**
- Embedded Instagram feed (live or mock data)
- Auto-fetch from Instagram API (with fallback)
- Image grid display
- Follow buttons linking to social profiles

**10. Newsletter Signup**
- Email capture form
- Success/error handling with toast notifications
- Integration-ready for email services (Mailchimp, SendGrid)

### Business Features

**11. Hours & Availability**
- Weekly schedule display
- Real-time open/closed status
- Special closures/holidays support
- Time zone aware
- Beautiful hours badge component

**12. Location & Map**
- Full address display
- Google Maps embed ready
- "Get Directions" button
- Coordinates for delivery distance calculation

**13. Events & Catering**
- Event listing page
- Event description and details
- Catering inquiry form
- Event registration/booking links

**14. Contact & FAQ**
- Contact form with validation
- Phone and email display
- Frequently asked questions
- Hours and location info
- Social media links

### Admin Features

**15. Admin Dashboard**
- Product/menu management
- Price and unit management
- Blog post management and creation
- Image upload utilities
- Database connection testing
- Health check utilities
- Data migration tools (blog posts, menu items)
- Debug tools and logging

### Advanced Features

**16. AI Recommendations**
- AI-powered product recommendations
- Based on browsing history and purchases
- Personalized suggestions on homepage

**17. Multi-Tenant Architecture**
- Single codebase serves multiple restaurants
- Tenant-specific configuration files
- Isolated branding per tenant (colors, logo, name)
- Scalable to database-driven config

**18. SEO Optimization**
- Dynamic meta tags per page
- Semantic HTML structure
- Structured data ready
- Mobile-responsive design
- Fast performance (Lighthouse 95+ ready)

---

## Configuration Files

### Key Configuration Files Located at `/src/data/sample/`

**1. config.json** - Main configuration
- Restaurant name: "Shahirizada Fresh Market"
- Tagline: "Halal, never-frozen meats — freshly cut daily in Naperville"
- Theme colors (brand: #6B0F1A, accent: #E8D5BA)
- Contact info (phone, email)
- Address and GPS coordinates
- Integration settings:
  - POS: Toast
  - Ordering mode: Stripe
  - Pickup enabled: true
  - Delivery: DoorDash (max 8 miles)
  - Reservations: OpenTable
- Social media handles (Instagram: @akmammet)
- Instagram feed settings
- SEO meta tags
- Announcement banner text
- Newsletter and loyalty program config
- Feature toggles (catering, events, gift cards, careers)

**2. hours.json** - Operating hours
- Weekly schedule with opening/closing times
- Special closures/holidays
- Delivery time windows

**3. menu.json** - Product catalog
- Categories (Meats, Grocery, Prepared Foods, etc.)
- Menu items with:
  - Name, description, images
  - Prices and price units (per lb, per item, etc.)
  - Dietary tags
  - Popular/featured flags
  - Modifiers/options (toppings, sides, etc.)
  - Availability status

**4. blog.json** - Blog posts
- Post title, content, images
- Publication dates
- Author info
- Tags and categories

**5. delivery-zones.json** - Service areas
- Geographic boundaries for delivery
- Zone-specific fees
- Distance-based pricing

### Root Configuration
- **.npmrc** - JSR registry configuration
- **vite.config.ts** - Build tool configuration with path aliases
- **package.json** - Dependencies and scripts

---

## Development Setup

### Getting Started

```bash
npm install      # Install dependencies
npm run dev      # Start dev server on port 3000 (opens browser automatically)
npm run build    # Build for production to /build directory
```

### Scripts
- `npm run dev` - Development server with hot reload
- `npm run build` - Production build

### Build Configuration
- Output directory: `/build`
- Target: ES2020+
- Dev server on port 3000 with auto-open
- Optimized for performance with code splitting and lazy loading

---

## Key Integrations & External Services

### Payment & Orders
- Stripe (payment processing)
- Toast (POS system)

### Delivery
- DoorDash (delivery provider)
- Uber Eats (ready for integration)

### Reservations
- OpenTable (table booking)

### Social & Marketing
- Instagram (feed embed and auto-upload)
- Facebook (links and integration)

### Backend
- Supabase (authentication, database, storage)
- Hono functions (serverless backend)

### Email Services
- Ready for Mailchimp, SendGrid integration

---

## Notable Technical Patterns

### State Management
- Local React state for UI
- Context API for auth (AuthContext)
- Custom hooks (useConfig, useCart)
- localStorage for persistent data (cart, user session)
- Zustand-like patterns in lib/state.ts for global state

### Data Persistence
- Supabase for production data (users, orders, rewards)
- localStorage for client-side caching (cart, session)
- Mock API (mock-api.ts) for development without backend

### Responsive Design
- Mobile-first approach with Tailwind breakpoints
- Sticky navigation for mobile
- Floating action buttons for mobile UX
- Touch-optimized UI with large tap targets

### Performance
- Code splitting by route
- Image lazy loading
- Memoization for expensive calculations
- Tree-shaking enabled
- Optimized bundle (~200KB gzipped target)

---

## Extensive Documentation

The project includes 90+ markdown documentation files covering:
- Architecture guides (ARCHITECTURE.md)
- Feature specifications (FEATURES.md, COMPONENTS.md)
- Admin quickstart (ADMIN_QUICKSTART.md)
- Cart system documentation (CART_SYSTEM.md)
- Loyalty program setup (CART_REWARDS_SYSTEM.md)
- Blog management (BLOG_CONNECTION_COMPLETE.md)
- Deployment guides (DEPLOYMENT.md)
- Configuration guides (CONFIGURATION.md, CUSTOMIZATION.md)
- Quick start guides (QUICKSTART.md)
- Migration tools documentation
- And many more including bug fixes, feature completions, and guides

---

## Store Information

- **Business Name**: Shahirizada Fresh Market
- **Location**: Naperville, Illinois
- **Business Type**: Halal meat market and grocery store
- **Specialty**: Never-frozen, freshly cut daily halal meats
- **Instagram**: @akmammet
- **Tagline**: "Halal, never-frozen meats — freshly cut daily in Naperville"

---

## Summary

**Shahirizada Meat Market** is a sophisticated, production-ready e-commerce and content management platform built for a halal meat market. It's a modern React + TypeScript web application featuring a complete online ordering system, customer loyalty program, user authentication, blog management, social media integration, and a robust admin dashboard. The architecture is designed to be multi-tenant (supporting multiple restaurants from a single codebase), mobile-first, SEO-optimized, and ready for deployment to production platforms like Vercel or Netlify.

The tech stack leverages React 18, Tailwind CSS, shadcn/ui components, and Supabase for a scalable, maintainable solution with extensive documentation and demo pages for testing and development.
