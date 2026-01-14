# Deployment Checklist - WhatsApp & Uber Integration

## ✅ Code Changes Complete

All code has been updated to use **WhatsApp only** (no SMS).

## 🚀 Deploy Steps

### 1. Set Environment Secrets

```bash
npx supabase secrets set \
  TWILIO_ACCOUNT_SID="AC2d0fadf7ebdfdd167ac2dffb693b03c8" \
  TWILIO_AUTH_TOKEN="be723c5f95410f9040dc3a8b1aad99bb" \
  TWILIO_FROM_PHONE="+18773677077" \
  MERCHANT_PHONE_NUMBER="+17732170707" \
  UBER_CUSTOMER_ID="your_uber_customer_id" \
  UBER_CLIENT_ID="your_uber_client_id" \
  UBER_CLIENT_SECRET="your_uber_client_secret" \
  UBER_WEBHOOK_SIGNING_KEY="your_webhook_signing_key"
```

**Important**:
- Replace `your_uber_*` values with actual credentials from Uber Direct dashboard
- The Twilio and merchant phone values are already filled in

### 2. Deploy Edge Functions

```bash
npx supabase functions deploy market-server
```

### 3. Configure Uber Webhook

1. Go to [Uber Direct Dashboard](https://direct.uber.com/developer)
2. Navigate to **Developer** → **Webhooks**
3. Click **Create Webhook**
4. Enter webhook URL:
   ```
   https://your-project-id.supabase.co/functions/v1/market-server/webhooks/uber
   ```
5. Select events:
   - ✅ `event.delivery_status`
   - ✅ `event.courier_update`
   - ✅ `event.refund`
6. Save and copy the **Webhook Signing Key**
7. Set it as a secret:
   ```bash
   npx supabase secrets set UBER_WEBHOOK_SIGNING_KEY="your_signing_key_here"
   ```

### 4. WhatsApp Opt-In Setup

**CRITICAL**: Both customer and merchant must opt-in to receive WhatsApp messages.

#### Merchant Opt-In (Restaurant Owner)

Send this message from **+1 773 217 0707** to **+18773677077**:
```
join [your-twilio-sandbox-keyword]
```

#### Customer Opt-In

Each customer must send the same message from their phone before they can receive WhatsApp messages.

**Note**: This is required for Twilio sandbox. For production, you need an approved WhatsApp Business Account.

### 5. Verify Deployment

```bash
# Check secrets are set
npx supabase secrets list

# Watch logs in real-time
npx supabase functions logs market-server --tail
```

## 🧪 Testing

### Test Order Flow

1. Place a test order through the website
2. Check logs for confirmation:
   ```
   📧 Sending order notifications via WhatsApp
   📱 Sending order confirmation via WhatsApp: { to: '+...', orderNumber: '...' }
   ✅ WhatsApp sent: { to: 'whatsapp:+...', sid: 'SM...' }
   ```

### Test Delivery Status Updates

1. Create a test delivery (or wait for Uber to update real delivery)
2. Check logs for webhook:
   ```
   [Uber Webhook] Received event: event.delivery_status (delivery: del_xxx)
   📦 Uber status "pickup" mapped to order status "preparing"
   ✅ Order status updated: confirmed → preparing
   📲 Sending WhatsApp notification to customer
   📲 Sending WhatsApp notification to merchant
   ```

### Expected Order Status Flow

When working correctly:

1. **Order Placed** ← Customer places order
2. **Confirmed** ← Uber accepts delivery
3. **Preparing** ← Courier en route to restaurant (webhook: `pickup`)
4. **Ready** ← Courier picked up order (webhook: `pickup_complete`)
5. **Out for Delivery** ← Courier en route to customer (webhook: `dropoff`)
6. **Delivered** ← Order completed (webhook: `delivered`)

### WhatsApp Notifications Sent

**To Customer**:
- Order confirmed (after payment)
- All delivery status updates (preparing → delivered)

**To Merchant** (+1 773 217 0707):
- New order received
- All delivery status updates

## ⚠️ Common Issues

### Status Not Progressing

**Problem**: Order stays at "Confirmed"

**Solution**:
1. Check Uber webhook is configured (step 3 above)
2. Verify webhook signing key is correct
3. Check Edge Function logs for webhook events

### WhatsApp Not Sending

**Problem**: No WhatsApp messages received

**Solutions**:
1. Verify opt-in was completed (step 4 above)
2. Check phone numbers are in E.164 format (+country_code)
3. Verify Twilio secrets are set correctly
4. Check Edge Function logs for Twilio errors

### Still Receiving SMS

**Problem**: Getting SMS instead of WhatsApp

**Solution**: Redeploy Edge Functions (step 2 above)

## 📋 Verification Checklist

- [ ] All secrets set (`npx supabase secrets list`)
- [ ] Edge Function deployed
- [ ] Uber webhook configured in dashboard
- [ ] Webhook signing key set as secret
- [ ] Merchant opted in to WhatsApp (+1 773 217 0707)
- [ ] Test order placed successfully
- [ ] WhatsApp received by customer
- [ ] WhatsApp received by merchant
- [ ] Delivery status progressing (confirmed → preparing → ready → etc.)
- [ ] Logs show no errors

## 📚 Full Documentation

See [WHATSAPP_UBER_SETUP.md](./WHATSAPP_UBER_SETUP.md) for complete setup guide.

## 🆘 Support

If issues persist after following this checklist:

1. Check Edge Function logs:
   ```bash
   npx supabase functions logs market-server --tail
   ```

2. Look for specific error messages:
   - `❌ Twilio WhatsApp error:` → Twilio/WhatsApp issue
   - `❌ Courier task not found` → Uber webhook issue
   - `⚠️ MERCHANT_PHONE_NUMBER not configured` → Secret not set

3. Common error codes:
   - `63007` → WhatsApp recipient not opted in
   - `21211` → Invalid phone number format
   - Signature validation failed → Wrong webhook signing key
