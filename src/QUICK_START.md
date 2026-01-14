# 🚀 Tabsy Quick Start Guide

## Welcome to Tabsy!

Your complete restaurant ordering prototype is ready to use. Here's everything you need to get started in 5 minutes.

## ✅ What's Already Done

✨ **Fully functional ordering system** with:
- Beautiful home page with hero and featured items
- Complete menu with search and filters
- Shopping cart with quantity management
- Checkout flow (pickup or delivery)
- Order status tracking with timeline
- Mobile-first responsive design
- Mock API and data storage
- All components styled and animated

🎨 **Design system configured** with:
- Burnt orange brand color (#B64D2E)
- Rounded corners (1rem)
- Consistent spacing and typography
- Smooth animations
- Mobile and desktop layouts

📦 **Mock data included**:
- Sample restaurant config
- Full menu with 4 categories
- 14 menu items with images
- Operating hours
- All settings pre-configured

## 🎯 Try It Now

### 1. Browse the Demo
Just open the app! The default flow is ready:

**Home Page** → Click "Order Now"
↓
**Menu Page** → Click any item
↓
**Item Modal** → Add to cart
↓
**Cart** → Review items
↓
**Checkout** → Fill info, place order
↓
**Status** → Watch progress!

### 2. Test Features

**On Menu Page:**
- Search for "pizza" or "coffee"
- Click dietary filters (🌱 Vegetarian, etc.)
- Switch between category tabs
- Click "Popular" badged items
- Add items with special instructions

**In Cart:**
- Adjust quantities with + / - buttons
- Remove items with trash icon
- Notice real-time total updates
- Try "Clear Cart" button

**At Checkout:**
- Toggle between "Pickup" and "Delivery"
- If Delivery: enter an address
- Choose "ASAP" or schedule a time
- Add contact info (required fields)
- Select a tip percentage
- Click "Place Order"

**On Status Page:**
- Watch the timeline auto-progress
- See status change every few seconds:
  - Created → Accepted (1s)
  - Accepted → In Kitchen (2s)
  - In Kitchen → Ready (5s)
- For delivery: see driver steps too
- Notice timestamps appear
- Click "Back to Home"

### 3. Test Mobile
Resize your browser to < 480px wide:
- Bottom navigation bar appears
- Menu becomes single column
- Floating cart button shows up
- Everything stacks vertically
- Touch-friendly buttons

## 🎨 Customize Your Brand

### Step 1: Update Restaurant Info
Edit `/data/sample/config.json`:

```json
{
  "name": "Your Restaurant Name",
  "tagline": "Your delicious tagline",
  "theme": {
    "brand": "#B64D2E"  // Your brand color
  },
  "contact": {
    "phone": "+1 555-123-4567",
    "email": "hello@yourrestaurant.com"
  },
  "announcement": "🎉 Your promo message here!"
}
```

**Refresh the browser** - your changes appear immediately!

### Step 2: Customize Your Menu
Edit `/supabase/seed/menu.json`:

```json
{
  "categories": [
    {
      "id": "your-category",
      "name": "Your Category",
      "icon": "🍕",
      "description": "Your description",
      "items": [
        {
          "id": "your-item",
          "name": "Your Dish",
          "description": "Mouth-watering description",
          "price": 15.99,
          "image": "dish keyword",
          "dietary": ["vegetarian"],
          "popular": true
        }
      ]
    }
  ]
}
```

**Tips:**
- Use descriptive keywords for `image` (e.g., "grilled salmon", "chocolate cake")
- Images load from Unsplash automatically
- Add `"popular": true` to feature items
- Use `dietary` array for filter badges

### Step 3: Set Your Hours
Edit `/data/sample/hours.json`:

```json
{
  "regular": {
    "monday": { "open": "09:00", "close": "21:00" },
    "tuesday": { "open": "09:00", "close": "21:00" }
  },
  "special": {
    "2025-12-25": null
  }
}
```

Use `null` for closed days.

## 🎯 Common Customizations

### Change Brand Color Everywhere
Edit one line in config:
```json
"theme": { "brand": "#FF6B35" }
```
This color is used for:
- All buttons
- Menu item prices
- Progress indicators
- Icons and highlights
- Active states

### Add/Remove Menu Categories
In `/supabase/seed/menu.json`, each category is:
```json
{
  "id": "unique-id",
  "name": "Display Name",
  "icon": "🍔",
  "description": "Shown below tabs",
  "items": [...]
}
```

Categories appear as tabs on the menu page.

### Modify Dietary Filters
In `menu.json`, update `dietaryFilters`:
```json
{
  "dietaryFilters": [
    { "id": "vegan", "label": "Vegan", "icon": "🥬" },
    { "id": "keto", "label": "Keto", "icon": "🥑" }
  ]
}
```

Then tag items with the filter IDs:
```json
{
  "name": "Keto Bowl",
  "dietary": ["keto", "gluten-free"]
}
```

### Change Delivery Settings
In `config.json`:
```json
{
  "integrations": {
    "delivery": {
      "enabled": true,
      "provider": "doordash",
      "max_distance_miles": 8
    }
  }
}
```

Set `enabled: false` to remove delivery option.

### Disable Pickup or Delivery
In `config.json`:
```json
{
  "integrations": {
    "pickup": { "enabled": true },
    "delivery": { "enabled": false }
  }
}
```

## 🎭 Understanding Mock Data

### What Gets Stored
**In localStorage:**
- `tabsy-cart` - Your shopping cart items
- `tabsy-orders` - Order history

**From JSON files:**
- Config, menu, and hours load on app start
- Changes to JSON files require page refresh

### Order Flow (Mock)
When you place an order:
1. Order ID is generated (e.g., `ORD-1731234567`)
2. Saved to localStorage
3. Status automatically progresses:
   - Created (immediate)
   - Accepted (after 1 second)
   - In Kitchen (after 2 seconds)
   - Ready (after 5 more seconds)
4. For delivery: additional steps added

**This is purely frontend** - no server involved!

### Clearing Data
To reset everything:
1. Open browser dev tools (F12)
2. Go to Application tab
3. Clear localStorage
4. Refresh page

Or just clear your cart in the app!

## 📱 Responsive Breakpoints

The app automatically adjusts layout:

| Screen Size | Breakpoint | Changes |
|-------------|------------|---------|
| Mobile | < 640px | Single column, bottom nav |
| Tablet | 640px - 1024px | 2 columns, compact nav |
| Desktop | > 1024px | 3 columns, full nav |

Test by resizing your browser window!

## 🎨 Visual Customization

### Rounded Corners
Most elements use `rounded-2xl` (1rem). To change globally:

In `/styles/globals.css`:
```css
:root {
  --radius: 1rem;  /* Change this */
}
```

### Colors Beyond Brand
In `config.json`:
```json
{
  "theme": {
    "brand": "#B64D2E",    // Primary (buttons, highlights)
    "accent": "#F1E6D0",   // Secondary (backgrounds)
    "bg": "#FFFFFF",       // Page background
    "text": "#1B1B1B"      // Body text
  }
}
```

### Typography
Default sizes are set in `globals.css`. Components don't override unless needed.

## 🔧 Troubleshooting

### Cart is Empty After Refresh
**This is expected!** Cart is stored in localStorage but **cleared when you place an order**.

To keep cart across sessions:
- Don't place an order
- Or check `tabsy-cart` in localStorage

### Images Not Loading
Images come from Unsplash using the `image` keyword. Try more specific keywords:
- ✅ "grilled salmon bowl"
- ✅ "chocolate cake dessert"
- ❌ "fish" (too generic)

### Status Page Says "Not Found"
Order IDs are only valid for current session. After refresh, orders are cleared.

To keep orders:
- Orders stay in localStorage
- Access via `/status/[orderId]`
- Check `tabsy-orders` in dev tools

### Menu Not Showing
Check `menu.json` syntax:
- Valid JSON (no trailing commas)
- All quotes are double quotes
- All objects properly closed

### Changes Not Appearing
**JSON files require page refresh** to reload:
1. Make change to config/menu/hours
2. Save file
3. Refresh browser (Cmd/Ctrl + R)

## 📚 Documentation

We've created detailed guides:

1. **PROTOTYPE_GUIDE.md** - Features and customization
2. **DEMO_WALKTHROUGH.md** - Complete demo script
3. **COMPONENT_REFERENCE.md** - Component details
4. **SUMMARY.md** - Complete checklist
5. **QUICK_START.md** - This file!

## 🎉 What to Show in Demos

### The "Wow" Moments
1. **Hero to menu transition** - Click "Order Now"
2. **Item modal** - Beautiful detail view
3. **Add to cart** - Toast notification appears
4. **Floating cart button** - Scales in on mobile
5. **Checkout tabs** - Switch pickup ↔ delivery
6. **Status timeline** - Watch it auto-progress
7. **Mobile responsive** - Resize to show adaptation

### Key Messages
- ✅ "This is a complete ordering flow"
- ✅ "Everything works without a backend"
- ✅ "Fully customizable via JSON files"
- ✅ "Mobile-first, responsive design"
- ✅ "Production-ready UI components"
- ✅ "Can be white-labeled for any restaurant"

## 🚀 Next Steps

### For Demo/Prototype Use
You're done! Show it off as-is.

### For Production
See **SUMMARY.md** section "Next Steps for Production":
- Backend API needed
- Real payment integration
- POS and courier connections
- User authentication
- Database setup

### For More Customization
Read the other documentation files for deep dives into:
- Component architecture
- State management
- API integration points
- Design system details

## 💡 Pro Tips

1. **Test the full flow first** before customizing
2. **Change brand color early** to see it everywhere
3. **Update menu items** with your actual offerings
4. **Test mobile view** - that's where most users are
5. **Check all pages** (Home, Menu, Cart, Checkout, Status)
6. **Try edge cases** (empty cart, search no results)
7. **Show off animations** - they make it feel polished
8. **Explain it's a prototype** - manages expectations

## 🎊 You're Ready!

Your Tabsy restaurant ordering prototype is **fully functional and ready to demo**!

- All pages work
- All flows complete
- All data customizable
- All design polished
- All docs complete

**Now go show it off!** 🍽️✨

Have questions? Check the other documentation files for detailed info on every aspect of the platform.

Happy ordering! 🚀
