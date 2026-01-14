# SMS & Email Notification Improvements

## Overview
Enhanced the order confirmation notifications to include detailed order items and merchant contact information for better clarity and customer experience.

## Changes Made

### 1. Updated `twilio.ts` - Enhanced Notification Function
- Added `items` parameter to `sendOrderConfirmation()` function
- Added `merchantAddress` parameter to include store location
- Updated SMS and email templates to display order details

### 2. Updated `index.ts` - Enhanced Order Creation Flow
- Extract and format order items with modifiers
- Get merchant address from tenant configuration
- Pass formatted items and address to notification function

---

## New SMS Format Examples

### Customer SMS (Before)
```
Order Confirmed! #123456

Thank you John Smith!

Order Total: $45.50
Type: Pickup
Ready: 3:30 PM

Shahirizada Fresh Market
```

### Customer SMS (After) ✅
```
Order Confirmed! #123456

Thank you John Smith!

YOUR ORDER:
2x Lamb Chops - $24.00
1x Ground Beef (2 lbs) - $16.00
1x Pita Bread - $5.50

Total: $45.50
Type: Pickup
Ready: 3:30 PM

Shahirizada Fresh Market
+1 (630) 961-3000
3124 Illinois Rte 59 #158, Naperville, IL 60564
```

---

### Merchant SMS (Before)
```
🔔 NEW ORDER #123456

Customer: John Smith
Items: 3
Total: $45.50
Type: Pickup

Please prepare order.
```

### Merchant SMS (After) ✅
```
🔔 NEW ORDER #123456

Customer: John Smith
Phone: +1 (630) 555-1234

ORDER ITEMS:
2x Lamb Chops - $24.00
1x Ground Beef (2 lbs) - $16.00
1x Pita Bread - $5.50

Total: $45.50
Type: Pickup
Ready by: 3:30 PM

Please prepare order.
```

---

## Email Enhancements

### Customer Email
- **Added**: Itemized order list with quantities and prices
- **Added**: Merchant contact section at bottom with:
  - Business name
  - Phone number
  - Full address
- **Improved**: Better formatting with clear sections

### Platform Owner Email
- **Added**: Order items table with columns (Qty, Item, Price)
- **Improved**: Better structured information for monitoring

### Platform SMS
- **Added**: Brief item summary (first 3 items)
- Shows "+X more" if order has more than 3 items

---

## Benefits

### For Customers
✅ Know exactly what they ordered without checking the app
✅ Can call or visit the store with contact info readily available
✅ Better transparency and peace of mind
✅ Can verify order details immediately

### For Merchants
✅ See exactly what needs to be prepared
✅ Have customer phone number for quick contact if needed
✅ Don't need to check dashboard for order details
✅ Faster order fulfillment with clear instructions

### For Platform
✅ Better order monitoring with full details
✅ Quick overview of what's being ordered
✅ Enhanced reporting and insights

---

## Technical Implementation

### Data Flow
1. Order placed with items from cart
2. Items formatted with modifiers and totals calculated
3. Merchant address extracted from tenant configuration
4. **Two separate merchant phone numbers**:
   - `merchantNotificationPhone`: Phone TO send order notifications TO merchant
   - `merchantContactPhone`: Phone TO display TO customers (from frontend config)
5. All data passed to `sendOrderConfirmation()`
6. SMS and emails sent with complete information

### Important: Merchant Phone Number Separation
The system uses TWO different merchant phone numbers for different purposes:

1. **Merchant Notification Phone** (`merchantNotificationPhone`)
   - Used to SEND order notifications TO the merchant
   - Configured via environment variable or database tenant config
   - Example: The merchant's personal/business phone for receiving alerts

2. **Merchant Contact Phone** (`merchantContactPhone`)
   - Used to DISPLAY TO customers in their confirmation SMS/email
   - Pulled from frontend config: `+1 (630) 961-3000`
   - This is the PUBLIC customer service number
   - Only shown if configured (won't show customer's own phone by mistake!)

### Item Formatting
- Quantities displayed (e.g., "2x")
- Item names included
- Individual item totals shown (including modifiers)
- Clean, readable format

### Address Formatting
```javascript
const merchantAddress = `${pickupDetails.address.line1}, ${pickupDetails.address.city}, ${pickupDetails.address.state} ${pickupDetails.address.zip}`;
```

### Item Calculation
```javascript
const formattedItems = items.map((item: any) => {
  const modsTotal = item.mods?.reduce((acc: number, mod: any) => acc + (mod.price ?? 0), 0) ?? 0;
  return {
    name: item.name,
    qty: item.qty,
    price: (item.price + modsTotal) * item.qty,
  };
});
```

---

## Files Modified

1. **[supabase/functions/market-server/twilio.ts](supabase/functions/market-server/twilio.ts)**
   - Updated `sendOrderConfirmation()` function signature
   - Enhanced customer SMS template
   - Enhanced merchant SMS template
   - Enhanced customer email template
   - Enhanced platform owner email template
   - Enhanced platform SMS template

2. **[supabase/functions/market-server/index.ts](supabase/functions/market-server/index.ts#L1367-L1402)**
   - Extract merchant address from tenant config
   - Format items with modifiers
   - Pass items and address to notification function

---

## Testing Checklist

- [ ] Test pickup order notification
- [ ] Test delivery order notification
- [ ] Test order with modifiers (e.g., "extra cheese")
- [ ] Test order with multiple items
- [ ] Test order with single item
- [ ] Verify merchant address displays correctly
- [ ] Verify merchant phone displays correctly
- [ ] Test SMS character limit (keep under 1600 chars)
- [ ] Test email rendering on mobile
- [ ] Test email rendering on desktop

---

## Notes

- SMS messages automatically truncate if too long (rare for typical orders)
- For very large orders (10+ items), SMS will still show all items
- Email has no character limit, so all items always shown
- Platform SMS shows only first 3 items + count for brevity
- All prices displayed in dollars with 2 decimal places
- Merchant contact info pulled from tenant configuration in database

---

## Future Improvements (Optional)

- Add estimated preparation time per item
- Include special instructions in merchant SMS
- Add order modification/cancellation link in email
- Include allergen information in notifications
- Add reorder link in email
- Include loyalty points earned in confirmation

---

**Status**: ✅ Completed and Ready for Testing
**Date**: 2025-11-16
**Version**: 1.0
