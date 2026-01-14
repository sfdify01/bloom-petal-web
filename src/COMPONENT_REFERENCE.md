# 📦 Tabsy Component Reference

Quick reference guide for all components in the Tabsy ordering platform.

## 🎨 Layout Components

### Navigation
**Location:** `/components/Navigation.tsx`
**Purpose:** Top navigation bar with logo and menu links
**Props:**
- `brandName` - Restaurant name
- `brandColor` - Theme color for active states
- `phone` - Contact phone number
- `onNavigate` - Navigation handler
- `currentPath` - Current route for active state

**Features:**
- Desktop: Full horizontal menu
- Mobile: Hamburger menu
- Sticky on scroll
- Brand logo/name
- Call button

---

### AnnouncementBar
**Location:** `/components/AnnouncementBar.tsx`
**Purpose:** Top promotional banner
**Props:**
- `message` - Announcement text
- `brandColor` - Background color

**Features:**
- Dismissible (X button)
- Full width
- Emoji support
- Centered text

---

### FooterCompact
**Location:** `/components/FooterCompact.tsx`
**Purpose:** Site footer with links and info
**Props:**
- `config` - Full restaurant config
- `onNavigate` - Navigation handler

**Features:**
- Multi-column layout
- Social media links
- Quick links (Menu, About, etc.)
- Copyright notice
- Responsive grid

---

### StickyActionBar
**Location:** `/components/StickyActionBar.tsx`
**Purpose:** Mobile bottom navigation
**Props:**
- `brandColor` - Icon color
- `phone` - Contact phone
- `address` - Restaurant address
- `onNavigate` - Navigation handler

**Features:**
- Fixed to bottom (mobile only)
- 3 actions: Menu, Call, Directions
- Icon + label
- Opens phone dialer
- Opens Google Maps

---

## 🍽️ Menu Components

### MenuGrid
**Location:** `/components/MenuGrid.tsx`
**Purpose:** Main menu display with categories
**Props:**
- `categories` - Array of menu categories
- `dietaryFilters` - Filter options
- `brandColor` - Theme color

**Features:**
- Category tabs (sticky on scroll)
- Search bar
- Dietary filter badges
- Grid of item cards
- Click to open modal
- Popular badges
- Responsive columns (1/2/3)

---

### MenuItemModal
**Location:** `/components/MenuItemModal.tsx`
**Purpose:** Item detail popup with add to cart
**Props:**
- `item` - Menu item data
- `brandColor` - Theme color
- `dietaryFilters` - For dietary badges
- `onClose` - Close handler

**Features:**
- Large item image
- Description and price
- Dietary badges
- Add-ons list
- Special instructions textarea
- Quantity selector
- Add to cart button
- Shows total price with quantity
- Toast notification on add

**State:**
- `quantity` - Item quantity
- `note` - Special instructions

---

## 🛒 Cart Components

### CartSheet
**Location:** `/components/CartSheet.tsx`
**Purpose:** Slide-up cart drawer
**Props:**
- `open` - Sheet open state
- `onOpenChange` - Open/close handler
- `onCheckout` - Checkout button handler
- `brandColor` - Theme color

**Features:**
- Uses `useCart` hook (no need to pass items)
- Slide animation from bottom
- Item list with images
- Quantity controls per item
- Remove button per item
- Subtotal display
- "Proceed to Checkout" button
- Empty state with CTA
- Auto-calculates totals

---

## 💳 Checkout Components

### FulfillmentTabs
**Location:** `/components/checkout/FulfillmentTabs.tsx`
**Purpose:** Toggle between Pickup and Delivery
**Props:**
- `value` - Current selection ('pickup' | 'delivery')
- `onChange` - Selection change handler
- `pickupEnabled` - Enable pickup option
- `deliveryEnabled` - Enable delivery option

**Features:**
- Tab switcher UI
- Icons for each option
- Description text
- Disabled state if not enabled

---

### AddressForm
**Location:** `/components/checkout/AddressForm.tsx`
**Purpose:** Delivery address input
**Props:**
- `onResolve` - Address validation callback
- `initialAddress` - Prefill address
- `storeLocation` - Restaurant location
- `maxDistance` - Max delivery radius

**Features:**
- Street address input
- Apt/suite input
- Delivery instructions
- City, state, zip
- Distance calculation (mock)
- Validation
- Out-of-range warning

---

### TimePicker
**Location:** `/components/checkout/TimePicker.tsx`
**Purpose:** ASAP or scheduled time selection
**Props:**
- `mode` - 'asap' or 'later'
- `windows` - Available time slots
- `selectedWindow` - Current selection
- `onSelect` - Selection handler

**Features:**
- ASAP toggle (default)
- Schedule dropdown
- Time slot generation
- Respects hours of operation
- 15-minute intervals

---

### TipSelector
**Location:** `/components/checkout/TipSelector.tsx`
**Purpose:** Tip amount picker
**Props:**
- `subtotal` - Order subtotal
- `onTipChange` - Tip change handler
- `initialTip` - Default tip

**Features:**
- Preset percentages (15%, 18%, 20%)
- Custom amount option
- No tip option
- Shows dollar amounts
- Highlights selected option

---

### PaymentSelector
**Location:** `/components/checkout/PaymentSelector.tsx`
**Purpose:** Payment method input
**Props:**
- `mode` - 'stripe' or 'pos'
- `amount` - Order total
- `onIntent` - Payment intent handler
- `posEnabled` - Enable POS option

**Features:**
- Mock credit card form
- Card number, expiry, CVV
- "Pay at Pickup/Delivery" option
- Stripe-style UI
- Validation (basic)

---

### FeeBreakdown
**Location:** `/components/checkout/FeeBreakdown.tsx`
**Purpose:** Order summary with fees
**Props:**
- `totals` - Complete totals object

**Features:**
- Subtotal
- Delivery fee (if applicable)
- Tax
- Tip
- Grand total
- Formatted currency

---

## 📊 Status Components

### StatusTracker
**Location:** `/components/status/StatusTracker.tsx`
**Purpose:** Visual order progress timeline
**Props:**
- `status` - Current order status
- `timeline` - Timestamp records
- `fulfillment` - 'pickup' or 'delivery'

**Features:**
- Different steps for pickup vs delivery
- Color-coded status icons:
  - Green: Completed
  - Blue: In progress
  - Gray: Upcoming
- Animated spinner for active step
- Timestamps for completed steps
- Vertical timeline with connecting lines
- Status descriptions

**Pickup Steps:**
1. Order Placed
2. Confirmed
3. Preparing
4. Ready for Pickup

**Delivery Steps:**
1. Order Placed
2. Confirmed
3. Preparing
4. Ready
5. Driver En Route
6. Picked Up
7. Delivered

---

### MapEta
**Location:** `/components/status/MapEta.tsx`
**Purpose:** Live tracking map placeholder
**Props:**
- `driverLocation` - Driver GPS coords
- `deliveryLocation` - Destination address
- `eta` - Estimated time
- `trackingUrl` - External tracking link

**Features:**
- Map placeholder (gray box)
- Location pin icon
- ETA display
- Driver status indicator
- "Track on DoorDash/Uber" link

---

### SupportButton
**Location:** `/components/status/SupportButton.tsx`
**Purpose:** Contact restaurant options
**Props:**
- `phone` - Restaurant phone
- `email` - Restaurant email
- `orderId` - Order reference

**Features:**
- Call button (opens dialer)
- Email button (opens mail client)
- Pre-fills order ID in email
- Icon + text buttons
- Responsive layout

---

## 🏠 Home Components

### HeroSection
**Location:** `/components/HeroSection.tsx`
**Purpose:** Landing page hero with CTAs
**Props:**
- `brandName` - Restaurant name
- `tagline` - Subtitle text
- `brandColor` - CTA button color
- `heroImage` - Background image URL
- `onOrderClick` - Order button handler
- `onReserveClick` - Reserve button handler

**Features:**
- Full-width hero (70vh)
- Background image with overlay
- Centered content
- Two CTA buttons
- Animated entrance
- Scroll indicator
- Responsive height

---

### HoursBadge
**Location:** `/components/HoursBadge.tsx`
**Purpose:** Operating hours display
**Props:**
- `hours` - Hours data
- `variant` - 'inline' | 'card'
- `brandColor` - Theme color

**Features:**
- Current day highlighted
- Open/Closed status
- All days of week
- Formatted time display
- "Open Now" indicator
- Card or inline style

---

### ReviewCarousel
**Location:** `/components/ReviewCarousel.tsx`
**Purpose:** Customer testimonials slider
**Props:**
- `brandColor` - Star rating color

**Features:**
- Auto-rotating carousel
- Star ratings
- Customer names and dates
- Navigation dots
- Pause on hover
- Mock review data

---

### MapCard
**Location:** `/components/MapCard.tsx`
**Purpose:** Location map and directions
**Props:**
- `address` - Restaurant address
- `brandColor` - Theme color

**Features:**
- Google Maps embed or placeholder
- Full address display
- "Get Directions" button
- Opens in Google Maps
- Responsive embed

---

### NewsletterForm
**Location:** `/components/NewsletterForm.tsx`
**Purpose:** Email signup form
**Props:**
- `brandColor` - Button color
- `brandName` - Restaurant name

**Features:**
- Email input
- Subscribe button
- Mock form submission
- Success message
- Privacy disclaimer

---

### SocialGrid
**Location:** `/components/SocialGrid.tsx`
**Purpose:** Instagram-style photo grid
**Props:**
- `instagram` - Instagram handle
- `facebook` - Facebook handle
- `brandColor` - Theme color

**Features:**
- Grid of images (mock)
- Follow buttons
- Links to social profiles
- Responsive grid
- Hover effects

---

## 🎯 Page Components

### Home
**Location:** `/pages/Home.tsx`
**Purpose:** Landing page layout
**Sections:**
- Hero section
- Hours badge
- Featured menu items (3 popular items)
- Reviews carousel
- Location map
- Social grid
- Newsletter signup

---

### Menu
**Location:** `/pages/Menu.tsx`
**Purpose:** Full menu browsing page
**Features:**
- Colored header with title
- MenuGrid component
- Floating cart button (mobile)
- CartSheet integration
- Item count badge

---

### Cart
**Location:** `/pages/Cart.tsx`
**Purpose:** Full-page cart management
**Features:**
- Item list with images
- Quantity controls
- Remove buttons
- Clear cart option
- Subtotal display
- Empty state
- Checkout button (fixed bottom)

---

### Checkout
**Location:** `/pages/Checkout.tsx`
**Purpose:** Complete checkout flow
**Sections:**
- Fulfillment method
- Delivery address (conditional)
- Time picker
- Contact information
- Tip selector
- Payment method
- Order summary
- Fee breakdown
- Submit button

**Validation:**
- Required fields enforced
- Error messages
- Form submission handling

---

### Status
**Location:** `/pages/Status.tsx`
**Purpose:** Order tracking page
**Features:**
- Order ID in header
- Success confirmation
- ETA card
- Status timeline
- Map (delivery only)
- Location display
- Order details
- Price breakdown
- Support button

**Data Loading:**
- Fetches order by ID
- Real-time updates via polling
- Error state if order not found

---

### About
**Location:** `/pages/About.tsx`
**Purpose:** Restaurant story and info

---

### Events
**Location:** `/pages/Events.tsx`
**Purpose:** Events and catering info

---

### Contact
**Location:** `/pages/Contact.tsx`
**Purpose:** Contact form and info

---

## 🎣 Hooks

### useCart
**Location:** `/hooks/useCart.ts`
**Purpose:** Cart state management
**Returns:**
- `items` - Array of cart items
- `cart` - Alias for items
- `count` - Total item count
- `totals` - Subtotal calculation
- `isOpen` - Cart sheet state
- `setIsOpen` - Toggle cart sheet
- `addToCart` - Add item with qty/mods/note
- `updateQuantity` - Change item qty
- `removeItem` - Remove by lineId
- `clearCart` - Empty entire cart

**Features:**
- localStorage persistence
- Auto-calculates totals
- Generates unique line IDs
- Opens cart on add

---

### useConfig
**Location:** `/hooks/useConfig.ts`
**Purpose:** Load restaurant configuration
**Returns:**
- `config` - Restaurant config
- `hours` - Operating hours
- `menu` - Menu data

**Features:**
- Loads from JSON files
- Caches in state
- Loading state
- Error handling

---

## 🎨 UI Components (shadcn/ui)

Located in `/components/ui/`

Essential components used:
- **Button** - Primary CTAs
- **Card** - Container boxes
- **Sheet** - Slide-out panels (cart)
- **Dialog** - Modals (item details)
- **Input** - Text fields
- **Textarea** - Multi-line input
- **Label** - Form labels
- **Tabs** - Category switcher
- **Badge** - Pills and tags
- **Separator** - Divider lines
- **Select** - Dropdown menus
- **Checkbox** - Boolean inputs
- **Radio** - Single choice

All components are pre-styled with Tailwind and match the design system.

---

## 🎯 Quick Component Finder

Need to modify...?

| Need | Component | Location |
|------|-----------|----------|
| Top nav bar | Navigation | `/components/Navigation.tsx` |
| Promo banner | AnnouncementBar | `/components/AnnouncementBar.tsx` |
| Bottom mobile nav | StickyActionBar | `/components/StickyActionBar.tsx` |
| Footer | FooterCompact | `/components/FooterCompact.tsx` |
| Menu grid | MenuGrid | `/components/MenuGrid.tsx` |
| Item modal | MenuItemModal | `/components/MenuItemModal.tsx` |
| Cart drawer | CartSheet | `/components/CartSheet.tsx` |
| Pickup/Delivery tabs | FulfillmentTabs | `/components/checkout/FulfillmentTabs.tsx` |
| Address form | AddressForm | `/components/checkout/AddressForm.tsx` |
| Time picker | TimePicker | `/components/checkout/TimePicker.tsx` |
| Tip options | TipSelector | `/components/checkout/TipSelector.tsx` |
| Payment form | PaymentSelector | `/components/checkout/PaymentSelector.tsx` |
| Order timeline | StatusTracker | `/components/status/StatusTracker.tsx` |
| Tracking map | MapEta | `/components/status/MapEta.tsx` |
| Hero banner | HeroSection | `/components/HeroSection.tsx` |
| Hours badge | HoursBadge | `/components/HoursBadge.tsx` |

---

## 💡 Tips

1. **All components use the same `brandColor` prop** for consistency
2. **Rounded corners** use Tailwind class `rounded-2xl` (1rem)
3. **Icons** come from `lucide-react` package
4. **Animations** use `motion/react` (Framer Motion)
5. **Forms** have validation with helpful error messages
6. **Images** use `ImageWithFallback` component for reliability
7. **Mobile detection** uses `md:` breakpoint (768px)
8. **Toast notifications** use Sonner library

---

## 🚀 Common Modifications

### Change Brand Color
Update in `/data/sample/config.json`:
```json
"theme": { "brand": "#YOUR_COLOR" }
```

### Add Menu Category
Edit `/supabase/seed/menu.json`:
```json
{
  "id": "new-category",
  "name": "New Category",
  "icon": "🎉",
  "items": [...]
}
```

### Modify Checkout Steps
Edit `/pages/Checkout.tsx` - add/remove Card sections

### Change Status Steps
Edit `/components/status/StatusTracker.tsx` - modify `statusSteps` object

### Adjust Time Slots
Edit `/lib/eta.ts` - modify `generateTimeWindows()` function

---

**All components are documented, typed, and ready to customize!** 🎉
