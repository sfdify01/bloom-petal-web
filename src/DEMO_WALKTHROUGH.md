# 🍽️ Tabsy Restaurant Ordering - Demo Walkthrough

## Quick Start

This prototype is a **fully functional restaurant ordering system** that works entirely in the browser with no backend required. Everything is interactive and ready to demo!

## 🎬 Complete Demo Flow

### Step 1: Landing on Home Page
- **What you'll see:**
  - Beautiful hero section with restaurant image and call-to-action buttons
  - Announcement bar at the top with promotional message
  - Featured menu items (popular dishes)
  - Hours of operation badge
  - Customer reviews carousel
  - Location map card
  - Instagram/social media grid
  - Newsletter signup form
  
- **Try this:**
  - Click "Order Now" button → Takes you to Menu page
  - Click "Make a Reservation" → Opens reservation link (if configured)
  - Scroll through featured items
  - Use the sticky bottom bar on mobile (Menu, Call, Directions)

### Step 2: Browse the Menu
- **What you'll see:**
  - Category tabs (Breakfast, Lunch & Dinner, Drinks, Desserts)
  - Search bar at the top
  - Dietary filter badges (Vegetarian, Vegan, Gluten-Free)
  - Grid of menu item cards with photos, names, prices
  - "Popular" badges on featured items
  
- **Try this:**
  - Click on category tabs to switch between menu sections
  - Type in the search box (e.g., "pizza", "coffee")
  - Click dietary filter badges to filter items
  - Click any menu item card → Opens detailed modal

### Step 3: View Item Details & Add to Cart
- **What you'll see:**
  - Large item photo
  - Item name, description, and price
  - Dietary badges (if applicable)
  - Add-ons information (if available)
  - Special instructions text area
  - Quantity selector
  - "Add to Cart" button with total price
  
- **Try this:**
  - Type special instructions (e.g., "No onions, extra sauce")
  - Use - and + buttons to adjust quantity
  - Click "Add to Cart"
  - Toast notification appears confirming item was added
  - Notice the floating cart button appears (mobile) with item count

### Step 4: Review Your Cart
**Option A: Quick View (Slide-out Sheet)**
- Click the floating cart button on menu page
- Sheet slides up from bottom showing:
  - All items with quantities
  - Quantity controls for each item
  - Remove button for each item
  - Subtotal
  - "Proceed to Checkout" button

**Option B: Full Cart Page**
- Click cart icon in navigation
- See full-page cart with:
  - Item images and details
  - Modifiers and special notes
  - Quantity controls
  - Item subtotals
  - Grand total
  - "Clear Cart" option
  
- **Try this:**
  - Adjust quantities using + and - buttons
  - Remove items using trash icon
  - Add more items (go back to menu)
  - Click "Proceed to Checkout" when ready

### Step 5: Checkout
- **What you'll see:**
  - Back button to return to cart
  - Item count in header
  - Multiple sections in cards:

**A. Fulfillment Method**
- Toggle between "Pickup" and "Delivery"
- Icons and descriptions for each option

**B. Delivery Address (if Delivery selected)**
- Street address input
- Apt/Suite input
- Instructions field
- Delivery fee calculated based on distance

**C. Time Selection**
- ASAP option (default)
- Schedule for later with time slot dropdown
- Shows available time windows

**D. Contact Information**
- First name and last name (required)
- Phone number (required)
- Email (optional)

**E. Tip**
- Preset tip percentages (15%, 18%, 20%)
- Custom amount option
- No tip option

**F. Payment**
- Mock credit card form
- Card number, expiry, CVV fields
- "Pay at Pickup" option (if POS mode)

**G. Order Summary**
- All items with quantities
- Fee breakdown:
  - Subtotal
  - Delivery fee (if applicable)
  - Tax
  - Tip
  - Grand total
  
- **Try this:**
  - Toggle between Pickup and Delivery
  - Try entering a delivery address
  - Select scheduled time vs ASAP
  - Fill in contact information
  - Select a tip percentage
  - Click "Place Order" button

### Step 6: Order Confirmation & Status Tracking
**Immediate redirect to Status Page showing:**

**Success Message (first 2 seconds)**
- Green confirmation card
- "Order Placed Successfully!" message
- Order ID displayed

**ETA Card**
- Clock icon
- Estimated pickup/delivery time
- Time updates as order progresses

**Order Progress Timeline**
- Visual timeline with status indicators
- For **Pickup** orders:
  1. ✓ Order Placed (green)
  2. ✓ Confirmed (green, ~1 second)
  3. 🔄 Preparing (blue, animated, ~2 seconds)
  4. ✓ Ready for Pickup (green)
  
- For **Delivery** orders:
  1. ✓ Order Placed
  2. ✓ Confirmed
  3. 🔄 Preparing
  4. ✓ Ready
  5. 🚗 Driver En Route (~3 seconds)
  6. 🚗 Picked Up (~5 seconds)
  7. ✓ Delivered (~8 seconds)

**Live Tracking (Delivery only)**
- Map placeholder with tracking indicator
- Driver location (simulated)
- ETA countdown

**Location Card**
- Shows delivery address (for delivery)
- Shows restaurant address (for pickup)
- Special instructions displayed

**Order Details**
- Complete item list
- Price breakdown with all fees
- Order ID and timestamp

**Support Button**
- Call restaurant option
- Email support option
  
- **Try this:**
  - Watch the status automatically progress through stages
  - See timestamps appear for each completed stage
  - For delivery orders, watch driver status updates
  - Click "Back to Home" to return
  - Try visiting the status page with the order ID

## 🎯 Key Features to Demonstrate

### Mobile Experience
1. **Responsive Design**
   - Open in mobile viewport (< 480px)
   - All elements stack vertically
   - Large touch targets
   - Bottom navigation bar appears

2. **Floating Cart Button**
   - Appears on menu page after adding items
   - Shows item count badge
   - Displays current total
   - Animated entrance

3. **Slide-up Sheets**
   - Cart sheet slides from bottom
   - Smooth animations
   - Easy to dismiss

### Desktop Experience
1. **Wide Layout**
   - Multi-column menu grid (3 columns)
   - Side-by-side cart in modal
   - Expanded navigation
   - More whitespace

2. **Hover States**
   - Menu items scale slightly on hover
   - Button hover effects
   - Smooth transitions

### Animations & Micro-interactions
1. **Stagger Animations**
   - Menu items fade in sequentially
   - Cart items animate in one-by-one
   - Status timeline reveals progressively

2. **Motion**
   - Hero scroll indicator bounces
   - Cart button scales in
   - Success confirmation pulses
   - Loading spinners rotate

3. **Transitions**
   - Page changes are instant but smooth
   - Modals fade in/out
   - Sheets slide up/down

## 🎨 Customization Points to Show

### 1. Brand Color (#B64D2E - Burnt Orange)
Used throughout:
- Primary buttons
- Hero CTA
- Menu item prices
- Category highlights
- Progress indicators
- Icons and accents
- Border highlights

### 2. Rounded Corners
Everything uses rounded corners:
- Buttons: rounded-2xl (1rem)
- Cards: rounded-2xl
- Inputs: rounded-2xl
- Images: rounded-xl
- Badges: rounded-full

### 3. Typography
Clean, readable fonts:
- Headings are bold and prominent
- Body text is comfortable to read
- Prices are emphasized
- Labels are subtle

## 💾 Data & State Management

### What's Stored Locally
1. **Cart Items** (`localStorage: tabsy-cart`)
   - All items with quantities
   - Modifiers and special notes
   - Persists between sessions

2. **Orders** (`localStorage: tabsy-orders`)
   - Order history
   - Current order status
   - Timestamps for tracking

3. **Config & Menu** (loaded from JSON)
   - Restaurant settings
   - Menu categories and items
   - Hours of operation

### Mock API Simulation
The app simulates real API behavior:
- Network delays (500ms)
- Order creation returns order ID
- Status updates happen automatically
- Real-time updates via polling (2s intervals)

## 🔧 Testing Scenarios

### Happy Path
1. Add 3 items to cart
2. Proceed to checkout
3. Choose delivery
4. Enter all information
5. Place order
6. Watch status progress to completion

### Edge Cases
1. **Empty Cart**
   - Go directly to /cart
   - See empty state with CTA to menu

2. **Search & Filter**
   - Search for non-existent item
   - See "no results" message
   - Clear search/filters

3. **Quantity Management**
   - Try to reduce quantity below 1
   - Button is disabled
   - Max quantity unlimited

4. **Form Validation**
   - Try to submit checkout without required fields
   - See error messages
   - Fill required fields to proceed

## 📱 Mobile vs Desktop Differences

| Feature | Mobile | Desktop |
|---------|--------|---------|
| Navigation | Bottom sticky bar | Top nav bar |
| Cart | Slide-up sheet | Full page |
| Menu Grid | 1 column | 3 columns |
| Hero Height | 60vh | 70vh |
| Category Tabs | Scrollable horizontal | All visible |
| Checkout Form | Single column | May use grid |

## 🎭 What's Mock/Fake

- **Images**: Unsplash placeholder images
- **Orders**: Stored locally, cleared on cart empty
- **Payments**: No real charges made
- **Delivery**: No real courier dispatch
- **POS**: No real Toast/Square integration
- **Status Updates**: Automatic progression for demo
- **ETA**: Calculated based on mock data
- **Map**: Static placeholder, no real GPS

## ✨ What's Real

- **Cart Logic**: Full quantity management
- **Price Calculations**: Tax, fees, tips all calculated
- **Form Validation**: Required fields enforced
- **Search**: Real-time filtering
- **Dietary Filters**: Actual item filtering
- **Responsive Design**: True mobile/tablet/desktop
- **Accessibility**: ARIA labels, keyboard nav
- **State Management**: React hooks
- **Storage**: LocalStorage persistence

## 🚀 Going to Production

To make this production-ready:
1. Replace mock API with real backend
2. Add Stripe payment processing
3. Integrate Toast/Square POS (optional)
4. Connect DoorDash/Uber delivery APIs
5. Add user authentication
6. Implement real-time websockets
7. Set up proper database
8. Add error tracking (Sentry)
9. Set up analytics (Google Analytics)
10. Add automated tests

## 📞 Support & Questions

This is a **demo prototype** showcasing UI/UX design and frontend interactions. For production deployment, additional backend infrastructure and real integrations are required.

Enjoy exploring Tabsy! 🎉
