# 🔔 Webhook Setup Guide

This guide provides step-by-step instructions for configuring webhooks in **Stripe** and **Uber Direct** dashboards to enable real-time order and delivery updates.

---

## 📍 Your Webhook Endpoints

Your Supabase Edge Function webhooks are now deployed and ready to receive events:

### **Base URL:**
```
https://cdfllxxtgguyveowmdis.supabase.co/functions/v1/market-server
```

### **Webhook URLs:**

1. **Stripe Webhook:**
   ```
   https://cdfllxxtgguyveowmdis.supabase.co/functions/v1/market-server/webhooks/stripe
   ```

2. **Uber Direct Webhook:**
   ```
   https://cdfllxxtgguyveowmdis.supabase.co/functions/v1/market-server/webhooks/uber
   ```

---

## 🔷 Stripe Webhook Setup (Multi-Tenant Platform)

**Important:** Since this is a Tabsy multi-tenant platform using Stripe Connect, you need to create **TWO webhook endpoints** - one for platform events and one for connected account events.

### Endpoint 1: Platform Account Webhook

#### Step 1: Access Stripe Webhook Dashboard

1. Go to [https://dashboard.stripe.com/webhooks](https://dashboard.stripe.com/webhooks)
2. Click **"Add endpoint"** button

#### Step 2: Configure Endpoint

**Endpoint URL:**
```
https://cdfllxxtgguyveowmdis.supabase.co/functions/v1/market-server/webhooks/stripe
```

**Description:** (Optional)
```
Tabsy Platform Webhook - Your Account
```

**Payload Style:**
- ✅ Select **"Snapshot payloads"** (traditional v1 events)
- ❌ Do NOT select thin payloads (v2 API)

**Events From:**
- ✅ Select **"Your account"** - Receive events from resources in this account

#### Step 3: Select Events to Listen

Enable the following events (check the boxes):

**✅ Payment Intent Events:**
- ✅ `payment_intent.succeeded` - Payment completed successfully
- ✅ `payment_intent.payment_failed` - Payment failed
- ✅ `payment_intent.canceled` - Payment was canceled

**✅ Charge Events:**
- ✅ `charge.refunded` - Charge was refunded
- ✅ `charge.dispute.created` - Customer disputed a charge

### Endpoint 2: Connected Accounts Webhook (Required for Stripe Connect)

#### Step 1: Create Second Endpoint

1. Click **"Add endpoint"** button again
2. Use the same webhook URL

**Endpoint URL:**
```
https://cdfllxxtgguyveowmdis.supabase.co/functions/v1/market-server/webhooks/stripe
```

**Description:** (Optional)
```
Tabsy Platform Webhook - Connected Accounts
```

**Payload Style:**
- ✅ Select **"Snapshot payloads"** (traditional v1 events)

**Events From:**
- ✅ Select **"Connected and v2 accounts"** - Receive events that fire in the context of connected accounts

#### Step 2: Select Connect Events

**✅ Connect Account Events:**
- ✅ `account.updated` - Connected account was updated
- ✅ `account.application.deauthorized` - Merchant disconnected their account
- ✅ `account.external_account.created` - Bank account added
- ✅ `account.external_account.deleted` - Bank account removed

**✅ Application Fee Events:**
- ✅ `application_fee.created` - Platform fee created
- ✅ `application_fee.refunded` - Platform fee refunded

**✅ Transfer Events:**
- ✅ `transfer.created` - Funds transferred to merchant
- ✅ `transfer.failed` - Transfer failed

### Step 3: Copy Webhook Signing Secrets

**Important:** You need to copy the signing secret from **BOTH** webhook endpoints.

#### For Platform Account Webhook:
1. Click on the "Your account" webhook endpoint
2. Under **"Signing secret"**, click **"Reveal"**
3. Copy the secret (starts with `whsec_...`)

#### For Connected Accounts Webhook:
1. Click on the "Connected accounts" webhook endpoint
2. Under **"Signing secret"**, click **"Reveal"**
3. Copy this secret too (starts with `whsec_...`)

**Note:** Both webhooks will use the same signing secret in your Supabase environment, so you only need to set it once. If they have different secrets, use the platform account secret.

### Step 4: Add Webhook Secret to Supabase

Run this command in your terminal (use the platform account webhook secret):

```bash
supabase secrets set STRIPE_WEBHOOK_SECRET="whsec_your_secret_here"
```

Replace `whsec_your_secret_here` with your actual signing secret from the platform account webhook.

### Step 5: Test the Webhooks

#### Test Platform Webhook:
1. In Stripe Dashboard, click on "Your account" webhook
2. Click **"Send test webhook"**
3. Select `payment_intent.succeeded` from the dropdown
4. Click **"Send test webhook"**
5. Check that you see a ✅ success response

#### Test Connect Webhook:
1. Click on "Connected accounts" webhook
2. Click **"Send test webhook"**
3. Select `account.updated` from the dropdown
4. Click **"Send test webhook"**
5. Check that you see a ✅ success response

---

## 🚗 Uber Direct Webhook Setup

### Step 1: Access Uber Direct Webhook Dashboard

1. Go to [https://direct.uber.com/](https://direct.uber.com/)
2. Sign in with your Uber Direct account
3. Click **"Developer"** tab on the left sidebar
4. Click **"Webhooks"** tab

### Step 2: Create Webhook

1. Click **"Create Webhook"** button

2. **Webhook URL:**
   ```
   https://cdfllxxtgguyveowmdis.supabase.co/functions/v1/market-server/webhooks/uber
   ```

3. **Webhook Name:** (Optional)
   ```
   Shahirizada Production
   ```

### Step 3: Select Event Types

You can use **ONE URL for all events** or create separate URLs. We recommend **one URL for all**.

Enable these events:

- ✅ **event.delivery_status** - Delivery status updates (pending → pickup → delivered)
- ✅ **event.courier_update** - Real-time courier location updates
- ✅ **event.refund** - Refund notifications

### Step 4: Save Webhook

1. Click **"Save"** button
2. Uber will show you a **Webhook Signing Key**
3. **IMPORTANT:** Copy this key immediately (you won't see it again!)

### Step 5: Add Webhook Signing Key to Supabase

Run this command in your terminal:

```bash
supabase secrets set UBER_WEBHOOK_SIGNING_KEY="your_signing_key_here"
```

Replace `your_signing_key_here` with the actual signing key from Uber.

### Step 6: Test the Webhook

Uber Direct webhooks will be tested automatically when you:
1. Create a test delivery (using RoboCourier in test mode)
2. Watch for webhook events in your Supabase logs

To verify webhooks are working:
```bash
supabase functions logs market-server --tail
```

Then create a test delivery and watch for:
```
[Uber Webhook] Received event: event.delivery_status
```

---

## 🔐 Security Notes

### Webhook Security

Both Stripe and Uber Direct webhooks are secured using HMAC signature verification:

- **Stripe:** Uses `STRIPE_WEBHOOK_SECRET` with `stripe-signature` header
- **Uber Direct:** Uses `UBER_WEBHOOK_SIGNING_KEY` with `x-uber-signature` header

**NEVER expose these secrets in your codebase!** They are stored securely as Supabase environment variables.

### What Happens When Webhooks Arrive?

#### Stripe Webhooks:
1. ✅ Signature verification using HMAC SHA-256
2. ✅ Update payment status in database
3. ✅ Create order events for tracking
4. ✅ Handle refunds and disputes

#### Uber Direct Webhooks:
1. ✅ Signature verification using HMAC SHA-256
2. ✅ Update delivery status (pending → pickup → delivered)
3. ✅ Track courier location in real-time
4. ✅ Update order status automatically
5. ✅ Create timeline events for customers

---

## 📊 Monitoring Webhooks

### View Webhook Logs

To see webhook activity in real-time:

```bash
supabase functions logs market-server --tail
```

### Successful Webhook Logs Look Like:

**Stripe:**
```
[Webhook] Received event: payment_intent.succeeded (evt_123...)
[Webhook] Successfully handled: payment_intent.succeeded
```

**Uber Direct:**
```
[Uber Webhook] Received event: event.delivery_status (delivery: del_123...)
📦 Uber delivery status webhook: { deliveryId: 'del_123...', status: 'delivered' }
✅ Order updated: { orderId: 'order_123', newStatus: 'delivered' }
[Uber Webhook] Successfully handled: event.delivery_status
```

### Webhook Failure Troubleshooting

If you see errors in logs:

1. **Invalid signature:**
   - Verify webhook signing secrets are set correctly
   - Check that secrets match the dashboard values

2. **Order not found:**
   - Ensure orders are being created with correct `external_id`
   - Check courier tasks are linking to Uber `delivery_id`

3. **Timeout errors:**
   - Webhooks should respond within 10 seconds
   - Check database connection is healthy

---

## ✅ Verification Checklist

After setup, verify everything works:

### Stripe Webhooks:
- [ ] Webhook endpoint created in Stripe Dashboard
- [ ] All 7 event types enabled
- [ ] Signing secret copied and set in Supabase
- [ ] Test webhook sent successfully
- [ ] Logs show successful event handling

### Uber Direct Webhooks:
- [ ] Webhook created in Uber Direct Dashboard
- [ ] All 3 event types enabled (delivery_status, courier_update, refund)
- [ ] Signing key copied and set in Supabase
- [ ] Test delivery shows webhook events in logs

---

## 🆘 Need Help?

### Stripe Support:
- Dashboard: [https://dashboard.stripe.com/webhooks](https://dashboard.stripe.com/webhooks)
- Docs: [https://stripe.com/docs/webhooks](https://stripe.com/docs/webhooks)
- Test mode: Use test API keys to safely test webhooks

### Uber Direct Support:
- Dashboard: [https://direct.uber.com/developer](https://direct.uber.com/developer)
- Docs: [https://developer.uber.com/docs/deliveries](https://developer.uber.com/docs/deliveries)
- Test mode: Use `test_specifications` with RoboCourier

### Supabase Logs:
```bash
# View all logs
supabase functions logs market-server

# Tail logs in real-time
supabase functions logs market-server --tail

# Filter specific events
supabase functions logs market-server | grep "Webhook"
```

---

## 🎉 You're All Set!

Your webhooks are now configured and ready to:

✅ Process payments securely via Stripe
✅ Track deliveries in real-time via Uber Direct
✅ Update order statuses automatically
✅ Notify customers of delivery progress
✅ Handle refunds and disputes

**Next Steps:**
1. Test with a real order (use test mode first!)
2. Monitor webhook logs to ensure everything works
3. Configure Google Maps API key for the new address picker (see below)

---

## 🗺️ Google Maps API Setup (For Modern Address Picker)

The new address picker requires a Google Maps API key for autocomplete and map features.

### Step 1: Get Google Maps API Key

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing
3. Enable these APIs:
   - Maps JavaScript API
   - Places API
   - Geocoding API
4. Create credentials (API Key)
5. Restrict the key to your domain for security

### Step 2: Add to Environment Variables

Create or update `.env` file in your project root:

```bash
VITE_GOOGLE_MAPS_API_KEY=your_google_maps_api_key_here
```

### Step 3: Restart Dev Server

```bash
npm run dev
```

Your modern address picker will now have:
✅ Google Places Autocomplete
✅ Visual map preview
✅ Browser geolocation support
✅ One-click address confirmation

---

**Documentation Version:** 1.0
**Last Updated:** 2025-01-13
**Edge Function Version:** 33 (with webhooks)
