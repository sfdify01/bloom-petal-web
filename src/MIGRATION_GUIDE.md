# 🚀 Migration to Next.js App Router with Full Ordering

## Overview

This project is being transformed from a simple SPA template into a comprehensive **Next.js App Router** application with end-to-end ordering capabilities, multi-tenant support, and POS/courier integrations.

## What's Been Created

### ✅ Core Infrastructure (Completed)

#### Type System (`/lib/types.ts`)
- Complete TypeScript interfaces for ordering
- `OrderInput`, `OrderRecord`, `OrderStatus` enum
- `MenuItem`, `CartItem`, `Totals` interfaces
- `TenantSettings`, `Location`, `CourierQuote`, `CourierJob`

#### Tenant Management (`/lib/tenant.ts`)
- Domain-based tenant resolver
- Settings loader (client & server)
- Theme CSS variable generator
- Multi-tenant architecture support

#### Business Logic
- **Pricing** (`/lib/pricing.ts`) - Subtotal, tax, fees, delivery fee calculation
- **ETA** (`/lib/eta.ts`) - Promise time calculation, time windows, SLA management
- **Validation** (`/lib/validation.ts`) - Zod schemas for order validation, delivery zone checks
- **Database** (`/lib/db.ts`) - In-memory order store (replaceable with real DB)

#### POS Adapters
- **Toast** (`/lib/pos/toast.ts`) - Create order, update, webhook parsing
- **Square** (`/lib/pos/square.ts`) - Full Square POS integration stub
- **Stripe Connect** (`src/components/cart/CheckoutStepDetails.tsx`, `supabase/functions/server/stripe.ts`) - Payment intents + transfer routing

#### Courier Adapters
- **DoorDash Drive** (`/lib/courier/doordash.ts`) - Quote, request delivery, ready signal
- **Uber Direct** (`/lib/courier/uber.ts`) - Quote, request delivery, pickup window updates

All adapters include:
- Mock responses for demo/development
- Real API structure ready for credentials
- Webhook event parsing
- Status mapping to internal order states

## Architecture Overview

```
┌─────────────────────────────────────────────────────┐
│                  Customer Web App                    │
│          (Next.js App Router + React)                │
├─────────────────────────────────────────────────────┤
│                                                       │
│  Pages: Home, Menu, Cart, Checkout, Status          │
│  Components: MenuGrid, Cart, Fulfillment, Status    │
│                                                       │
├─────────────────────────────────────────────────────┤
│                   API Routes                         │
│                                                       │
│  POST /api/orders         - Create order             │
│  POST /api/orders/[id]/ready - Mark ready            │
│  POST /api/courier        - Request delivery         │
│  POST /api/webhooks/pos   - POS events               │
│  POST /api/webhooks/courier - Courier events         │
│                                                       │
├─────────────────────────────────────────────────────┤
│                  Core Libraries                      │
│                                                       │
│  Tenant    Pricing    ETA    Validation    DB        │
│                                                       │
├─────────────────────────────────────────────────────┤
│              External Integrations                   │
│                                                       │
│  ┌──────────┐    ┌─────────────┐                    │
│  │   POS    │    │  Couriers   │                    │
│  │          │    │             │                    │
│  │ Toast    │    │ DoorDash    │                    │
│  │ Square   │    │ Uber        │                    │
│  │ (POS optional)│             │                    │
│  └──────────┘    └─────────────┘                    │
│                                                       │
└─────────────────────────────────────────────────────┘
```

## Order Flow

### 1. Customer Orders
```
Menu Browse → Add to Cart → Checkout
   ↓
Select Fulfillment (Pickup/Delivery)
   ↓
Enter Details + Payment
   ↓
Submit Order
```

### 2. Backend Processing
```
Validate Order (Zod)
   ↓
Calculate Totals
   ↓
Confirm Payment (Stripe Connect)
   ↓
Optional POS sync (Toast/Square)
   ↓
Store Order Record (status: created)
   ↓
Return Order ID to Customer
```

### 3. Kitchen Workflow
```
POS receives order
   ↓
Kitchen marks "In Progress" → Webhook → Update status
   ↓
Kitchen marks "Ready" → Webhook → Update status
   ↓
If Delivery: Trigger courier request
```

### 4. Delivery Workflow (if applicable)
```
Order status: ready
   ↓
Request Courier (DoorDash/Uber)
   ↓
Courier accepts → status: driver_en_route
   ↓
Driver picks up → status: picked_up
   ↓
Driver delivers → status: delivered
```

## Status State Machine

```
created
  ↓
accepted (POS confirms)
  ↓
in_kitchen (Prep started)
  ↓
ready (Food ready)
  ↓
[IF PICKUP] → Customer picks up
[IF DELIVERY] ↓
courier_requested
  ↓
driver_en_route
  ↓
picked_up
  ↓
delivered
```

Terminal states: `rejected`, `canceled`, `failed`

## Multi-Tenant Configuration

### Tenant Structure
```
/tenants/
  ├── demo/
  │   ├── settings.json      # Main config
  │   ├── menu.json          # Menu items
  │   ├── hours.json         # Business hours
  │   ├── locations.json     # Store locations
  │   ├── seo.json           # SEO metadata
  │   └── logo.svg           # Brand logo
  │
  └── [restaurant-name]/
      ├── settings.json
      ├── ...
```

### Domain Mapping
```typescript
// In lib/tenant.ts
const domainMap = {
  'demo.tabsy.com': 'demo',
  'bistro.tabsy.com': 'bistro',
  'custom-domain.com': 'restaurant-slug',
};
```

### Theme Generation
```typescript
// From tenant settings
theme: {
  brand: "#D03A25",
  accent: "#F1E6D0",
  radius: "14px"
}

// Generates CSS variables
--color-brand: #D03A25;
--color-accent: #F1E6D0;
--radius: 14px;
```

## What Still Needs to Be Built

### 🔨 Immediate Next Steps

1. **Create Tenant Demo Data** (`/tenants/demo/`)
   - settings.json
   - menu.json (with modifiers, allergens)
   - hours.json
   - locations.json
   - seo.json

2. **API Routes** (`/app/api/`)
   - POST /api/orders/route.ts
   - POST /api/orders/[id]/ready/route.ts
   - POST /api/courier/route.ts
   - POST /api/webhooks/pos/route.ts
   - POST /api/webhooks/courier/route.ts

3. **Next.js Pages** (`/app/`)
   - Migrate existing pages to App Router
   - Add new ordering pages (cart, checkout, status)
   - Implement layouts and metadata

4. **Ordering Components**
   - CartSheet, CartPage
   - FulfillmentTabs (Pickup/Delivery)
   - TimePicker, AddressForm
   - PaymentSelector
   - StatusTracker, OrderTimeline

5. **State Management**
   - Cart state (Context + localStorage)
   - Order state
   - Checkout flow state

6. **Testing**
   - Playwright smoke tests
   - API endpoint tests
   - Order flow E2E tests

## Development Workflow

### Running the App
```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Visit with tenant override
http://localhost:3000?tenant=demo
```

### Adding a New Tenant
1. Create folder: `/tenants/[slug]/`
2. Add configuration files
3. Map domain in `lib/tenant.ts`
4. Deploy with environment variables

### Testing POS Integration
```bash
# Set environment variables
TOAST_API_KEY=your_key
TOAST_RESTAURANT_ID=your_id

# Or use mock mode (default)
# Adapters will return mock data
```

## Integration Points

### Where to Add Real Credentials

#### Toast POS
```typescript
// /lib/pos/toast.ts
const TOAST_API_URL = process.env.TOAST_API_URL;
const TOAST_API_KEY = process.env.TOAST_API_KEY;
```

#### DoorDash Drive
```typescript
// /lib/courier/doordash.ts
const DOORDASH_DEVELOPER_ID = process.env.DOORDASH_DEVELOPER_ID;
const DOORDASH_SIGNING_SECRET = process.env.DOORDASH_SIGNING_SECRET;
```

### Webhook Endpoints
```
POST https://your-domain.com/api/webhooks/pos
POST https://your-domain.com/api/webhooks/courier
```

Configure these in your POS/courier dashboards.

## Database Migration

Current: In-memory (`/lib/db.ts`)

For production, replace with:

```typescript
// Option 1: PostgreSQL with Prisma
import { PrismaClient } from '@prisma/client';

// Option 2: MongoDB
import { MongoClient } from 'mongodb';

// Option 3: Supabase
import { createClient } from '@supabase/supabase-js';
```

Schema will remain the same (`OrderRecord` type).

## SEO Implementation

### JSON-LD Structured Data
```typescript
// app/(site)/page.tsx
const structuredData = {
  "@context": "https://schema.org",
  "@type": "Restaurant",
  "name": settings.name,
  "address": { ... },
  "openingHoursSpecification": [ ... ],
  "menu": "https://..." 
};
```

### Meta Tags
```typescript
export async function generateMetadata({ params }) {
  const settings = await loadTenantSettings(params.tenant);
  return {
    title: settings.seo.title,
    description: settings.seo.description,
    openGraph: { ... }
  };
}
```

## Performance Optimizations

- [ ] next/image with priority for hero
- [ ] Route prefetching
- [ ] Static generation for public pages
- [ ] Dynamic imports for cart/checkout
- [ ] Image optimization pipeline
- [ ] Font preloading

## Security Considerations

- [ ] Rate limiting on API routes
- [ ] Input sanitization (Zod handles this)
- [ ] CORS configuration for webhooks
- [ ] API key rotation strategy
- [ ] PCI compliance for payment (use Stripe/Square SDKs)

## Current Status

**Phase 1: Foundation** ✅ COMPLETE
- Type system
- Core business logic
- POS/courier adapters
- Database layer

**Phase 2: Implementation** 🚧 IN PROGRESS
- Next.js App Router pages
- Ordering components
- API routes
- Tenant data

**Phase 3: Polish** ⏳ PENDING
- Testing suite
- Documentation
- Performance optimization
- Production deployment

## Questions & Notes

### Why Next.js App Router?
- Server Components for better performance
- Built-in API routes
- Streaming and Suspense support
- SEO-friendly by default
- File-based routing

### Why Multi-Tenant?
- Single codebase for all restaurants
- Easy white-labeling
- Centralized updates
- Scalable architecture

### Why POS-First?
- POS is source of truth for inventory
- Kitchen workflow integration
- Existing restaurant infrastructure
- Reliable order management

---

**Next Action:** Continue building API routes and Next.js pages, then create demo tenant data.
