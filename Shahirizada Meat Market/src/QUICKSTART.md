# ⚡ Quick Start Guide - Tabsy Restaurant Template

Get your restaurant website up and running in 15 minutes.

---

## ✅ Pre-Launch Checklist

### Step 1: Basic Configuration (5 minutes)

- [ ] **Update Restaurant Info**
  ```json
  // data/sample/config.json
  {
    "name": "Your Restaurant Name",
    "tagline": "Your tagline here"
  }
  ```

- [ ] **Set Brand Colors**
  ```json
  {
    "theme": {
      "brand": "#YOUR_COLOR",  // Primary brand color
      "accent": "#YOUR_COLOR"  // Secondary accent
    }
  }
  ```

- [ ] **Add Contact Information**
  ```json
  {
    "contact": {
      "phone": "+1 XXX-XXX-XXXX",
      "email": "hello@yourrestaurant.com"
    },
    "address": {
      "line1": "123 Main Street",
      "city": "Your City",
      "state": "ST",
      "zip": "12345"
    }
  }
  ```

### Step 2: Operating Hours (2 minutes)

- [ ] **Update Hours Schedule**
  ```json
  // data/sample/hours.json
  {
    "schedule": {
      "monday": { "open": "11:00", "close": "21:00", "closed": false },
      // Update for each day
    }
  }
  ```

### Step 3: Menu Setup (5 minutes)

- [ ] **Add Menu Categories**
  ```json
  // data/sample/menu.json
  {
    "categories": [
      {
        "id": "breakfast",
        "name": "Breakfast",
        "icon": "☕",
        "items": [...]
      }
    ]
  }
  ```

- [ ] **Add Menu Items**
  ```json
  {
    "id": "item-slug",
    "name": "Dish Name",
    "description": "Description here",
    "price": 14.99,
    "image": "dish photo",
    "dietary": ["vegetarian"],
    "popular": true
  }
  ```

### Step 4: Integrations (3 minutes)

- [ ] **Set Ordering System**
  ```json
  {
    "integrations": {
      "ordering": {
        "type": "toast",  // or "square", "clover"
        "url": "https://your-ordering-url.com"
      }
    }
  }
  ```

- [ ] **Set Reservation System**
  ```json
  {
    "reservations": {
      "type": "opentable",  // or "resy"
      "url": "https://your-reservation-url.com"
    }
  }
  ```

- [ ] **Add Social Media**
  ```json
  {
    "social": {
      "instagram": "your_handle",
      "facebook": "your_page"
    }
  }
  ```

---

## 🚀 Launch (Optional)

### SEO Setup
- [ ] Update page title and description in `config.json`
- [ ] Add location-based keywords
- [ ] Get Google Maps coordinates

### Content
- [ ] Write announcement bar message (or set to null)
- [ ] Prepare 3-5 customer reviews
- [ ] Upload restaurant photos

### Testing
- [ ] Test on mobile device
- [ ] Click all navigation links
- [ ] Test ordering integration
- [ ] Test reservation integration
- [ ] Verify phone and email links work

---

## 📱 Essential Tasks

### Minimum Required Changes
1. Restaurant name and tagline
2. Contact phone and email
3. Address and hours
4. At least 5 menu items
5. Ordering/reservation URLs

### Recommended Changes
1. Brand colors
2. Logo (or keep letter initial)
3. 10+ menu items across 2+ categories
4. Customer reviews
5. About page content
6. Social media handles

---

## 🎨 Customization Quick Reference

### Change Primary Color
```json
// config.json
"theme": { "brand": "#FF5733" }
```
This updates:
- Buttons
- Badges
- Navigation accents
- Links

### Change Announcement
```json
"announcement": "🎉 Your message here"
```
Or hide it:
```json
"announcement": null
```

### Hide Newsletter
```json
"newsletter": false
```

### Disable Features
```json
"features": {
  "catering": false,
  "events": false,
  "giftCards": false,
  "careers": false
}
```

---

## 🔧 Common Tasks

### Add a Menu Item
```json
// data/sample/menu.json - inside a category's items array
{
  "id": "new-item",
  "name": "New Dish",
  "description": "Delicious description",
  "price": 16.99,
  "image": "dish name",
  "dietary": [],
  "popular": false
}
```

### Mark Item as Popular
```json
{
  "popular": true  // Shows "Popular" badge
}
```

### Add Dietary Option
```json
{
  "dietary": ["vegetarian", "gluten-free"]
}
```

### Close for a Holiday
```json
// data/sample/hours.json
{
  "specialHours": [
    {
      "date": "2025-12-25",
      "note": "Closed for Christmas",
      "closed": true
    }
  ]
}
```

### Update Business Hours
```json
{
  "schedule": {
    "friday": {
      "open": "11:00",
      "close": "23:00",  // Changed from 21:00
      "closed": false
    }
  }
}
```

---

## 📞 Testing Checklist

After making changes:

- [ ] **Mobile**
  - [ ] All pages load
  - [ ] Bottom sticky bar works
  - [ ] Menu opens/closes
  - [ ] All buttons tap correctly

- [ ] **Desktop**
  - [ ] Navigation works
  - [ ] All pages display correctly
  - [ ] No layout issues
  - [ ] Images load

- [ ] **Links**
  - [ ] Phone number calls
  - [ ] Email opens mail client
  - [ ] Directions open maps
  - [ ] Order link works
  - [ ] Reservation link works
  - [ ] Social media links work

- [ ] **Functionality**
  - [ ] Menu search works
  - [ ] Menu filters work
  - [ ] Item modal opens
  - [ ] Newsletter form submits
  - [ ] Hours show correctly
  - [ ] Open/Closed badge accurate

---

## 🐛 Troubleshooting

### Config Not Loading
**Problem:** Site shows "Loading..." forever

**Solution:**
1. Check browser console for errors
2. Verify JSON syntax (use JSONLint.com)
3. Check file paths are correct
4. Hard refresh browser (Cmd/Ctrl + Shift + R)

### Colors Not Changing
**Problem:** Brand colors don't apply

**Solution:**
1. Clear browser cache
2. Verify hex color format (#RRGGBB)
3. Check config.json is saved
4. Restart dev server

### Images Not Showing
**Problem:** Menu images broken

**Solution:**
1. Check image paths in menu.json
2. Verify Unsplash search terms are valid
3. For custom images, ensure they're in /public/

### Hours Wrong
**Problem:** Shows closed when open

**Solution:**
1. Check timezone in hours.json
2. Verify time format is "HH:MM" (24-hour)
3. Check day name is lowercase
4. Verify current day's hours

---

## 🎯 Next Steps

After basic setup:

1. **Add Real Content**
   - Upload professional photos
   - Write detailed menu descriptions
   - Add real customer reviews
   - Complete About page

2. **Set Up Integrations**
   - Google Maps API key
   - Email service (Mailchimp, etc.)
   - Analytics (Google Analytics)
   - Social media pixels

3. **SEO Optimization**
   - Add structured data
   - Create sitemap
   - Submit to Google Search Console
   - Optimize meta descriptions

4. **Go Live**
   - Deploy to production
   - Configure custom domain
   - Test everything again
   - Monitor analytics

---

## 📚 Resources

- **Full Documentation:** README.md
- **Customization Guide:** CUSTOMIZATION.md
- **Deployment Guide:** DEPLOYMENT.md
- **Component Reference:** COMPONENTS.md

---

## 💡 Pro Tips

1. **Start Simple** - Launch with basic config, enhance later
2. **Test on Real Devices** - Don't just use browser dev tools
3. **Use Real Photos** - Professional food photography matters
4. **Keep Menu Updated** - Regular updates improve SEO
5. **Monitor Performance** - Use Lighthouse for speed checks
6. **Get Feedback** - Ask customers to test the site

---

## 🆘 Need Help?

- Check documentation files
- Review example config in `/data/sample/`
- Contact Tabsy support team
- Review component code for examples

---

**Ready to launch? Let's go! 🚀**
