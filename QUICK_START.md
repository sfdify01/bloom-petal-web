# 🚀 Quick Start - Complete System Deployment

## What Was Fixed

✅ **SMS + Email notifications** for all stakeholders (customer, merchant, platform)
✅ **Pickup orders auto-advance** (25 min ready time)
✅ **Delivery orders via Uber webhooks** (real-time status)
✅ **Multi-stakeholder notifications** (customer, merchant at +1 773 217 0707, platform at info@sfdify.com)
✅ **Professional SMS & Email templates** for all order events
✅ **Platform monitoring emails** with [REDIRECT] prefix for order tracking
✅ **Frontend shows correct status for both order types**
✅ **Real-time updates** (no page refresh needed)
✅ **Auto-cron via Supabase pg_cron** (no external services needed)

## Deploy in 3 Steps

**Note:** Pickup auto-updater cron is already configured via Supabase `pg_cron` - no external setup needed!

### 1️⃣ Deploy Edge Functions (2 commands)

```bash
npx supabase functions deploy market-server
npx supabase functions deploy pickup-status-updater
```

### 2️⃣ Set Secrets (1 command)

```bash
npx supabase secrets set \
  MERCHANT_PHONE_NUMBER="+17732170707" \
  TWILIO_ACCOUNT_SID="AC2d0fadf7ebdfdd167ac2dffb693b03c8" \
  TWILIO_AUTH_TOKEN="be723c5f95410f9040dc3a8b1aad99bb" \
  TWILIO_FROM_PHONE="+18773677077" \
  SENDGRID_API_KEY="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" \
  UBER_CUSTOMER_ID="your_uber_customer_id" \
  UBER_CLIENT_ID="your_uber_client_id" \
  UBER_CLIENT_SECRET="your_uber_secret" \
  UBER_WEBHOOK_SIGNING_KEY="your_webhook_signing_key"
```

**Note:** Replace `your_uber_*` values with actual credentials from [Uber Direct Dashboard](https://direct.uber.com/developer).

### 3️⃣ Configure Uber Webhook

1. Go to [Uber Direct Dashboard](https://direct.uber.com/developer) → Webhooks
2. Create webhook:
   - URL: `https://cdfllxxtgguyveowmdis.supabase.co/functions/v1/market-server/webhooks/uber`
   - Events: ✅ `event.delivery_status` ✅ `event.courier_update` ✅ `event.refund`
3. Copy **Webhook Signing Key**
4. Update secret:
   ```bash
   npx supabase secrets set UBER_WEBHOOK_SIGNING_KEY="paste_key_here"
   ```

---

## Test Everything

### ✅ Test Pickup Order (25 min flow)

```bash
# 1. Place pickup order on website
# 2. Check immediately - should show "Confirmed"
# 3. Wait 2 minutes - should show "Preparing"
# 4. Wait 25 minutes total - should show "Ready" + SMS sent
```

### ✅ Test Delivery Order (Uber flow)

```bash
# 1. Place delivery order on website
# 2. Check status progresses as Uber sends webhooks
# 3. Both customer & merchant get SMS at each step
```

### ✅ Check Logs

```bash
# Pickup updater
npx supabase functions logs pickup-status-updater --tail

# Main server (webhooks, orders)
npx supabase functions logs market-server --tail
```

---

## Expected Results

### 🛍️ Pickup Order Timeline
```
0:00  → Order Placed ✓
0:00  → Confirmed ✓
2:00  → Preparing ✓
25:00 → Ready ✓ (SMS sent to customer)
```

### 🚚 Delivery Order Timeline
```
0:00  → Order Placed ✓
~5:00 → Confirmed ✓ (Uber accepts)
~10:00 → Preparing ✓ (courier en route to pickup)
~20:00 → Ready ✓ (courier picks up)
~25:00 → Out for Delivery ✓ (courier en route to customer)
~60:00 → Delivered ✓
```

### 📱 SMS & Email Notifications

**Customer receives:**
- SMS: Order confirmation with order number, total, and ETA
- Email: Professional HTML email with order details
- SMS & Email: Status updates for delivery OR ready notification for pickup

**Merchant receives** (+1 773 217 0707):
- SMS: New order notifications with customer name, items count, total
- SMS: Status updates for all order changes

**Platform receives** (info@sfdify.com, partner@sfdify.com):
- Email: All order events with [REDIRECT] prefix for monitoring
- SMS to +1 773 217 0707: Summary notifications for new orders
- Full metadata for tracking and customer support

---

## Troubleshooting

### ❌ Pickup orders stuck at "Confirmed"

**Fix:**
1. Check pickup-status-updater is deployed: `npx supabase functions list`
2. Verify cron job is active:
   ```bash
   npx supabase db execute "SELECT jobname, schedule, active FROM cron.job WHERE jobname = 'pickup-status-updater';"
   ```
3. Manually trigger the function to test:
   ```bash
   curl -X POST https://cdfllxxtgguyveowmdis.supabase.co/functions/v1/pickup-status-updater
   ```

### ❌ Delivery orders stuck at "Created"

**Fix:**
1. Verify Uber webhook is configured (step 3)
2. Check signing key is correct
3. Check logs: `npx supabase functions logs market-server | grep Uber`

### ❌ No SMS or Email messages

**Fix:**
1. Check secrets are set: `npx supabase secrets list`
   - Verify TWILIO_ACCOUNT_SID, TWILIO_AUTH_TOKEN, TWILIO_FROM_PHONE
   - Verify SENDGRID_API_KEY
   - Verify MERCHANT_PHONE_NUMBER
2. Check logs for Twilio or SendGrid errors:
   ```bash
   npx supabase functions logs market-server --tail | grep -E "(Twilio|SendGrid|SMS|Email)"
   ```
3. Test notification system:
   - Place a test order
   - Check customer phone for SMS
   - Check customer email for email notification
   - Check merchant phone (+1 773 217 07 07) for SMS
   - Check platform emails (info@sfdify.com, partner@sfdify.com)

---

## Verify Deployment Checklist

- [ ] Both Edge Functions deployed
- [ ] All secrets set (check with `npx supabase secrets list`)
- [ ] Uber webhook configured in dashboard
- [ ] Webhook signing key set as secret
- [ ] Cron job active (automatic via `pg_cron` - verify with `SELECT * FROM cron.job`)
- [ ] Test pickup order placed - status advances automatically
- [ ] Test delivery order placed - receives Uber webhooks
- [ ] Logs show no errors

---

## Full Documentation

- **[ORDER_SYSTEM_COMPLETE.md](./ORDER_SYSTEM_COMPLETE.md)** - Complete technical documentation
- **[WHATSAPP_UBER_SETUP.md](./WHATSAPP_UBER_SETUP.md)** - WhatsApp & Uber setup guide
- **[DEPLOYMENT_CHECKLIST.md](./DEPLOYMENT_CHECKLIST.md)** - Detailed deployment steps

---

## Support

```bash
# Real-time logs
npx supabase functions logs market-server --tail
npx supabase functions logs pickup-status-updater --tail

# Check secrets
npx supabase secrets list

# Redeploy if needed
npx supabase functions deploy market-server
npx supabase functions deploy pickup-status-updater
```

🎉 **You're all set!** Both pickup and delivery orders now work perfectly with SMS notifications and auto-status progression.
