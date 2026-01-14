# Tabsy Restaurant Ordering Prototype

A modern, mobile-first restaurant ordering UI prototype built with React, Tailwind CSS, and shadcn/ui components.

## 🎯 Overview

This is a **fully functional frontend prototype** demonstrating a complete restaurant ordering flow from browsing the menu to order tracking. No backend required - everything works with mock data and localStorage.

## ✨ Features

### Pages
- **Home** - Hero section, featured items, hours, reviews, map, and newsletter
- **Menu** - Grid layout with categories, search, dietary filters, and item cards
- **Cart** - Item management with quantity controls and order summary
- **Checkout** - Pickup/Delivery options, customer info, time selection, and payment
- **Order Status** - Real-time tracking with timeline and ETA display

### Design
- **Mobile-first** responsive layout
- **Warm brand tone** with burnt orange accent (#B64D2E)
- **Smooth animations** and micro-interactions
- **Rounded corners** and modern card-based UI
- **Accessible** with proper ARIA labels and keyboard navigation

## 🎨 Customization

### Brand Colors
Edit `/data/sample/config.json`:
```json
{
  "theme": {
    "brand": "#B64D2E",    // Primary brand color
    "accent": "#F1E6D0",   // Accent color
    "bg": "#FFFFFF",       // Background
    "text": "#1B1B1B"      // Text color
  }
}
```

### Menu Items
Edit `/supabase/seed/menu.json`:
```json
{
  "categories": [
    {
      "id": "breakfast",
      "name": "Breakfast",
      "icon": "☕",
      "items": [
        {
          "id": "item-1",
          "name": "Avocado Toast",
          "description": "Fresh avocado on sourdough",
          "price": 14.00,
          "image": "avocado toast",
          "dietary": ["vegetarian"]
        }
      ]
    }
  ]
}
```

### Restaurant Info
Edit `/data/sample/config.json`:
```json
{
  "name": "Your Restaurant Name",
  "tagline": "Your tagline here",
  "contact": {
    "phone": "+1 555-123-4567",
    "email": "hello@yourrestaurant.com"
  },
  "address": {
    "line1": "123 Main St",
    "city": "Your City",
    "state": "ST",
    "zip": "12345"
  }
}
```

## 🚀 User Flow

```
Home → Menu → Select Items → Cart → Checkout → Order Status
```

### 1. Browse Menu
- Filter by dietary preferences (vegetarian, vegan, gluten-free)
- Search for specific items
- View item details in a modal
- Add items to cart with quantity and special notes

### 2. Review Cart
- Adjust quantities
- Remove items
- See running subtotal
- Proceed to checkout

### 3. Checkout
- Choose Pickup or Delivery
- Enter delivery address (for delivery orders)
- Select ASAP or schedule a time
- Provide contact information
- Add tip
- Enter payment details (mock)

### 4. Track Order
- View order status timeline
- See estimated pickup/delivery time
- Track delivery on map (for delivery orders)
- Contact support if needed

## 📱 Mobile Features

- **Sticky Action Bar** - Quick access to Call, Directions, and Menu
- **Floating Cart Button** - Shows item count and total on menu page
- **Slide-up Cart Sheet** - Quick cart review without leaving the page
- **Touch-optimized** - Large tap targets and swipe gestures

## 🎭 Mock Data & State

### Data Storage
- Cart items stored in `localStorage`
- Orders stored in `localStorage` with mock IDs
- Config and menu loaded from JSON files

### Mock API
- Simulates order creation and status updates
- Automatic status progression for demo purposes:
  - Created → Accepted (1s)
  - Accepted → In Kitchen (2s)
  - In Kitchen → Ready (varies)
  - For delivery: Ready → Driver En Route → Picked Up → Delivered

### Mock Integrations
- **POS**: Toast/Square adapters (no real API calls)
- **Payment**: Stripe mock (no real charges)
- **Delivery**: DoorDash/Uber mock (no real courier dispatch)

## 🎯 Design Tokens

Located in `/styles/globals.css`:

```css
:root {
  --radius-sm: 0.375rem;    /* Small elements */
  --radius-md: 0.5rem;      /* Medium elements */
  --radius-lg: 1rem;        /* Large cards */
  --radius-xl: 1.5rem;      /* Modals and sheets */
}
```

## 📦 Components

### Layout
- `Navigation` - Header with logo and nav links
- `AnnouncementBar` - Top promotional banner
- `StickyActionBar` - Bottom mobile action bar
- `FooterCompact` - Site footer

### Menu
- `MenuGrid` - Category tabs and item grid
- `MenuItemModal` - Item detail popup with add to cart

### Cart
- `CartSheet` - Slide-out cart drawer
- Cart page with full item management

### Checkout
- `FulfillmentTabs` - Pickup/Delivery switcher
- `AddressForm` - Delivery address input
- `TimePicker` - ASAP or scheduled time
- `TipSelector` - Preset tip options
- `PaymentSelector` - Mock payment form
- `FeeBreakdown` - Order summary with fees

### Status
- `StatusTracker` - Visual timeline of order progress
- `MapEta` - Live tracking map placeholder
- `SupportButton` - Contact restaurant

## 🔧 Technical Stack

- **React** - Component library
- **Tailwind CSS v4** - Styling
- **shadcn/ui** - UI components
- **Motion (Framer Motion)** - Animations
- **Lucide React** - Icons
- **Sonner** - Toast notifications

## 📸 Images

Images are dynamically loaded from Unsplash using the item's image keyword:
```typescript
src={`https://source.unsplash.com/400x300/?${item.image}`}
```

To use your own images:
1. Add images to `/public/images/`
2. Update menu items to reference local paths:
   ```json
   "image": "/images/avocado-toast.jpg"
   ```

## 🎨 Typography

Default typography is set in `/styles/globals.css` for a clean, consistent look. Components do NOT use Tailwind font size/weight classes unless specifically styling special elements.

## ♿ Accessibility

- Semantic HTML elements
- ARIA labels on interactive elements
- Keyboard navigation support
- High contrast color combinations
- Focus states on all interactive elements
- Alt text for images

## 🚀 Next Steps

To convert this prototype to production:

1. **Backend API** - Replace mock API with real endpoints
2. **Payment Integration** - Integrate real Stripe or payment processor
3. **POS Integration** - Connect to Toast or Square API (Stripe handles payments)
4. **Delivery Integration** - Connect to DoorDash Drive or Uber Direct
5. **Database** - Replace localStorage with proper database
6. **Authentication** - Add user accounts and order history
7. **Real-time Updates** - Implement Server-Sent Events or WebSocket
8. **Error Handling** - Add comprehensive error boundaries
9. **Analytics** - Add tracking for user behavior
10. **Testing** - Add unit and integration tests

## 📝 Notes

- All API calls are mocked - no real charges or orders
- Status updates happen automatically for demo purposes
- localStorage is cleared when cart is emptied
- Images are loaded from Unsplash with fallback handling
- Responsive design works on mobile, tablet, and desktop
- Dark mode styles are prepared but not enabled by default

## 🎉 Demo Flow

1. Open the app - see Hero and featured items
2. Click "Order Now" → Navigate to Menu
3. Browse categories, try dietary filters
4. Click an item → Modal opens
5. Add special instructions, select quantity
6. Click "Add to Cart" → Item added
7. Add more items (floating cart button shows count)
8. Click cart icon → Review items
9. Click "Proceed to Checkout"
10. Choose Pickup or Delivery
11. Fill in contact info
12. Select time (ASAP or scheduled)
13. Add tip and payment method
14. Click "Place Order"
15. Redirected to Status page
16. Watch order progress through stages

Enjoy your Tabsy prototype! 🍽️
