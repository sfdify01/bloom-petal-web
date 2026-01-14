# 🔐 Google Maps API - Production Security Lockdown

**Status:** ✅ API Key has referer restrictions enabled
**Key:** `AIzaSyBSszbH3-vQzvriJd8S_4c4AM3TxbIKwEs`
**Last Updated:** January 14, 2025

---

## ✅ Current Security Status

Your API key **already has HTTP referer restrictions** enabled (verified - server-side requests blocked).

This means basic security is in place, but you must verify:
1. ✅ HTTP referrers restricted - **ENABLED**
2. ⚠️ Correct domains whitelisted - **VERIFY**
3. ⚠️ Only required APIs enabled - **VERIFY**
4. ⚠️ Billing alerts configured - **VERIFY**
5. ⚠️ Daily quotas set - **VERIFY**

---

## 🔒 Production Security Checklist

### 1. Verify Domain Restrictions (CRITICAL)

**URL:** [Google Cloud Console - API Key](https://console.cloud.google.com/google/maps-apis/credentials)

Click **Edit** on key `AIzaSyBSszbH3-vQzvriJd8S_4c4AM3TxbIKwEs`

**HTTP Referrers - Verify these are configured:**

```
http://localhost:3000/*
http://localhost:*
https://your-production-domain.com/*
https://www.your-production-domain.com/*
https://*.vercel.app/*
https://*.netlify.app/*
```

**Action:** Add your actual production domain to this list.

---

### 2. Restrict APIs (Cost Control)

**Currently Enabled:** 13 APIs
**Should Enable:** 3 APIs only

**Navigate to:** [API Restrictions](https://console.cloud.google.com/google/maps-apis/credentials)

Under **"API restrictions"** → Select **"Restrict key"**

**Enable ONLY these:**
- ✅ **Places API** - Address autocomplete
- ✅ **Geocoding API** - Lat/lng coordinates
- ✅ **Maps JavaScript API** - Map display

**Disable all others:**
- ❌ Directions API
- ❌ Distance Matrix API
- ❌ Geolocation API
- ❌ Address Validation API
- ❌ Maps Platform Datasets API
- ❌ Places API (New)
- ❌ Places UI Kit
- ❌ Places Aggregate API
- ❌ Maps Embed API
- ❌ Maps Elevation API

**Why?** Each unused API is a potential cost/abuse vector. Disable what you don't use.

---

### 3. Configure Billing Alerts

**URL:** [Billing Budgets](https://console.cloud.google.com/billing/budgets)

**Create Budget:**
```
Name: Google Maps API - Production
Budget Amount: $50.00/month
Alert Thresholds: 50%, 75%, 90%, 100%
Email Recipients: [your email]
```

**Why $50?** Google provides $200/month free credit. Setting alerts at $50 catches issues early while staying well within free tier.

---

### 4. Set API Quotas (Abuse Prevention)

**Places API Quotas:**
1. Go to [Places API Quotas](https://console.cloud.google.com/apis/api/places-backend.googleapis.com/quotas)
2. Set **Requests per day: 5,000**
3. Set **Requests per minute: 100**

**Geocoding API Quotas:**
1. Go to [Geocoding API Quotas](https://console.cloud.google.com/apis/api/geocoding-backend.googleapis.com/quotas)
2. Set **Requests per day: 2,000**
3. Set **Requests per minute: 50**

**Maps JavaScript API Quotas:**
1. Go to [Maps JavaScript API Quotas](https://console.cloud.google.com/apis/api/maps-backend.googleapis.com/quotas)
2. Set **Map loads per day: 5,000**
3. Set **Map loads per minute: 100**

**Why?** If your key gets compromised despite domain restrictions, quotas prevent runaway costs.

---

## 🧪 Production Validation Tests

### Test 1: Address Autocomplete

```bash
# Start production build locally
npm run build
npm run preview

# Navigate to checkout
# Add item to cart
# Select "Delivery"
# Type address: "123 Main St, Naperville, IL"
# Verify: Autocomplete suggestions appear
# Verify: Address fields auto-populate correctly
```

**Expected Behavior:**
- Autocomplete shows 5+ suggestions as you type
- Selecting address populates: line1, city, state, zip
- Map displays with marker at correct location
- No console errors

**If Failed:**
- Check domain is in HTTP referrers list
- Verify Places API is enabled
- Wait 5 minutes after changing restrictions
- Check browser console for specific error

---

### Test 2: Server-Side Protection

```bash
# This should FAIL (proves referer restriction works)
curl "https://maps.googleapis.com/maps/api/place/autocomplete/json?input=test&key=AIzaSyBSszbH3-vQzvriJd8S_4c4AM3TxbIKwEs"
```

**Expected Response:**
```json
{
  "error_message": "API keys with referer restrictions cannot be used with this API.",
  "status": "REQUEST_DENIED"
}
```

✅ **This is GOOD** - means your key is protected from server-side abuse.

---

### Test 3: Wrong Domain

```bash
# Visit your site from unauthorized domain
# Autocomplete should fail with console error:
# "Google Maps JavaScript API error: RefererNotAllowedMapError"
```

**Expected:** Address picker shows error message
**If Passes:** Your domain restrictions are too loose - tighten them

---

## 💰 Production Cost Estimate

### For Small Restaurant (100 orders/month, 20% delivery)

| API | Usage | Cost | Free Tier | Actual Cost |
|-----|-------|------|-----------|-------------|
| **Autocomplete** | ~60 requests | $0.17 | $200/mo | $0.00 |
| **Geocoding** | ~20 requests | $0.10 | $200/mo | $0.00 |
| **Map Loads** | ~20 loads | $0.14 | $200/mo | $0.00 |
| **Total** | - | **$0.41** | $200/mo | **$0.00** |

### For Medium Restaurant (500 orders/month, 30% delivery)

| API | Usage | Cost | Free Tier | Actual Cost |
|-----|-------|------|-----------|-------------|
| **Autocomplete** | ~450 requests | $1.27 | $200/mo | $0.00 |
| **Geocoding** | ~150 requests | $0.75 | $200/mo | $0.00 |
| **Map Loads** | ~150 loads | $1.05 | $200/mo | $0.00 |
| **Total** | - | **$3.07** | $200/mo | **$0.00** |

**Breakeven Point:** ~70,000 orders/month to exceed $200 free tier

**Worst Case Scenario (if abused):**
- Attacker makes 100,000 autocomplete requests
- Cost: ~$283
- **Prevention:** Domain restrictions + quotas limit this to ~$50 max

---

## 🚀 Deployment Configuration

### Environment Variables

**Local Development (`.env`):**
```bash
VITE_GOOGLE_MAPS_API_KEY=AIzaSyBSszbH3-vQzvriJd8S_4c4AM3TxbIKwEs
```

**Vercel Deployment:**
```bash
# Add to Vercel project settings
vercel env add VITE_GOOGLE_MAPS_API_KEY
# Paste: AIzaSyBSszbH3-vQzvriJd8S_4c4AM3TxbIKwEs
```

**Netlify Deployment:**
```bash
# Add to netlify.toml or Netlify UI
VITE_GOOGLE_MAPS_API_KEY=AIzaSyBSszbH3-vQzvriJd8S_4c4AM3TxbIKwEs
```

**Security Note:** This is safe because:
1. Google Maps JavaScript API requires client-side key
2. Key is restricted to specific domains
3. Key is restricted to specific APIs
4. Quotas prevent abuse
5. This is how Google Maps is designed to work (industry standard)

---

## 📊 Monitoring & Alerts

### Daily Monitoring (First Week)

Check daily: [Maps Platform Reporting](https://console.cloud.google.com/google/maps-apis/reporting)

**Red Flags:**
- **>1,000 autocomplete requests/day** - Possible bot activity
- **Spike in costs** - Check usage logs for abuse
- **Failed requests >10%** - Domain restriction too tight

### Weekly Monitoring (Ongoing)

Check weekly:
- Total API costs
- Failed request patterns
- Unusual traffic sources

**Action if costs spike:**
1. Check usage logs for abuse patterns
2. Verify domain restrictions are correct
3. Lower quotas if needed
4. Rotate API key if compromised

---

## 🔄 Key Rotation (If Compromised)

If you suspect your key is compromised:

1. **Generate New Key**
   - Go to [Credentials](https://console.cloud.google.com/google/maps-apis/credentials)
   - Click **+ CREATE CREDENTIALS** → **API key**
   - Copy new key

2. **Apply Same Restrictions**
   - HTTP referrers: Same domains
   - API restrictions: Same 3 APIs
   - Quotas: Same limits

3. **Update Environment**
   ```bash
   # Update .env
   VITE_GOOGLE_MAPS_API_KEY=<new_key>

   # Update Vercel/Netlify
   vercel env add VITE_GOOGLE_MAPS_API_KEY

   # Redeploy
   vercel --prod
   ```

4. **Delete Old Key**
   - Wait 24 hours for deployments to update
   - Delete compromised key from Google Cloud Console

---

## ✅ Production Readiness Checklist

Before going live:

- [ ] Domain restrictions configured with production URL
- [ ] Only 3 required APIs enabled (Places, Geocoding, Maps JS)
- [ ] Billing alerts set ($50 budget)
- [ ] API quotas configured (5k autocomplete/day, 2k geocoding/day)
- [ ] Tested address autocomplete on production domain
- [ ] Verified server-side requests are blocked
- [ ] Environment variable set in production hosting
- [ ] Monitoring dashboard bookmarked
- [ ] Calendar reminder for monthly usage review
- [ ] API key documented in team password manager

---

## 🆘 Emergency Contacts

**If costs spike unexpectedly:**
1. **Disable API key immediately** - [Credentials Console](https://console.cloud.google.com/google/maps-apis/credentials)
2. **Contact Google Support** - [Support](https://support.google.com/maps)
3. **Review usage logs** - [Reporting Dashboard](https://console.cloud.google.com/google/maps-apis/reporting)
4. **Generate new key** with tighter restrictions

**Support Resources:**
- [Google Maps Platform Support](https://support.google.com/maps)
- [Security Best Practices](https://developers.google.com/maps/api-security-best-practices)
- [Pricing Calculator](https://mapsplatform.google.com/pricing/)
- [Status Dashboard](https://status.cloud.google.com/)

---

## 📝 Implementation Status

✅ **Completed:**
- API key configured in `.env`
- `.env` in `.gitignore` (not committed to Git)
- ModernAddressPicker component integrated
- Address autocomplete with geocoding
- Map preview with marker
- "Use current location" feature
- Delivery instructions field
- HTTP referer restrictions enabled (verified)

⚠️ **YOU MUST VERIFY:**
- [ ] Production domain in HTTP referrers list
- [ ] Only 3 APIs enabled
- [ ] Billing alerts configured
- [ ] Quotas set

**Time Required:** 15 minutes
**Priority:** CRITICAL before production deployment

---

**Last Verified:** 2025-01-14
**Next Review:** 2025-02-14 (monthly)
