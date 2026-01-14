# WhatsApp & Uber Direct Setup Guide

This guide explains how to set up WhatsApp notifications via Twilio and Uber Direct delivery webhooks for the Shahirizada Meat Market ordering system.

## Overview

The system sends notifications via **WhatsApp only** (no SMS) to:
- **Customers**: Order confirmations and delivery status updates
- **Restaurant Owner**: New orders and real-time delivery status updates

## Required Secrets

Set these secrets in Supabase:

```bash
# Twilio Configuration (for WhatsApp)
TWILIO_ACCOUNT_SID=your_account_sid
TWILIO_AUTH_TOKEN=your_auth_token
TWILIO_FROM_PHONE=+your_whatsapp_enabled_number

# Merchant Notification Number (restaurant owner)
MERCHANT_PHONE_NUMBER=+17732170707

# Uber Direct Configuration
UBER_CUSTOMER_ID=your_uber_customer_id
UBER_CLIENT_ID=your_uber_client_id
UBER_CLIENT_SECRET=your_uber_client_secret
UBER_WEBHOOK_SIGNING_KEY=your_webhook_signing_key
```

### Setting Secrets

```bash
# Set all secrets at once
npx supabase secrets set \
  TWILIO_ACCOUNT_SID="your_sid" \
  TWILIO_AUTH_TOKEN="your_token" \
  TWILIO_FROM_PHONE="+18773677077" \
  MERCHANT_PHONE_NUMBER="+17732170707" \
  UBER_CUSTOMER_ID="your_customer_id" \
  UBER_CLIENT_ID="your_client_id" \
  UBER_CLIENT_SECRET="your_secret" \
  UBER_WEBHOOK_SIGNING_KEY="your_signing_key"
```

## WhatsApp Setup (Twilio)

### 1. Prerequisites

- Twilio account (https://www.twilio.com/)
- WhatsApp-enabled phone number from Twilio

### 2. Enable WhatsApp on Twilio Number

1. Go to [Twilio Console](https://console.twilio.com/)
2. Navigate to **Messaging** → **Try it out** → **Send a WhatsApp message**
3. Follow instructions to connect your number to WhatsApp
4. Your `TWILIO_FROM_PHONE` must be WhatsApp-enabled

### 3. WhatsApp Template Messages

Twilio WhatsApp requires pre-approved message templates for the first 24 hours after a user opts in. After that, you can send freeform messages.

**Important**: Recipients must opt-in to receive WhatsApp messages by sending a specific message to your Twilio number first.

#### Opt-in Process

Customers and the merchant must send this message to your Twilio WhatsApp number:
```
join [your-sandbox-keyword]
```

Example: `join market-fresh`

### 4. Phone Number Format

All phone numbers must be in E.164 format:
- ✅ Correct: `+17732170707` (US)
- ✅ Correct: `+14155551234` (US)
- ❌ Wrong: `0530 473 3299`
- ❌ Wrong: `(415) 555-1234`

The system automatically formats US numbers, but international numbers must include the country code.

## Uber Direct Setup

### 1. Create Uber Direct Account

1. Go to [https://direct.uber.com/](https://direct.uber.com/)
2. Sign up for a developer account
3. Navigate to the **Developer** tab

### 2. Get API Credentials

1. In the Uber Direct Dashboard, go to **Developer** → **API Credentials**
2. Copy the following:
   - **Customer ID** (UUID format)
   - **Client ID**
   - **Client Secret**
3. Set these as environment secrets (see above)

### 3. Configure Webhook

**CRITICAL**: The webhook must be configured correctly for order status updates to work.

1. In Uber Direct Dashboard, go to **Developer** → **Webhooks**
2. Click **Create Webhook**
3. Enter the following details:

#### Webhook URL
```
https://your-project-id.supabase.co/functions/v1/market-server/webhooks/uber
```

Replace `your-project-id` with your actual Supabase project ID.

#### Events to Subscribe
Select ALL of these events:
- ✅ `event.delivery_status` - Delivery status changes
- ✅ `event.courier_update` - Courier location updates
- ✅ `event.refund` - Refund events

4. Click **Save**
5. **Copy the Webhook Signing Key** that appears
6. Set it as `UBER_WEBHOOK_SIGNING_KEY` secret

### 4. Test Webhook

To test your webhook is working:

1. Create a test delivery in Uber Direct Dashboard
2. Check Supabase Edge Function logs:
   ```bash
   npx supabase functions logs market-server
   ```
3. You should see webhook events coming through:
   ```
   [Uber Webhook] Received event: event.delivery_status (delivery: del_xxx)
   ✅ Order updated: { orderId: xxx, newStatus: 'confirmed' }
   ```

## Order Status Flow

When everything is configured correctly, orders will progress through these statuses:

### Customer View
1. **Order Placed** (immediately after payment)
2. **Confirmed** (delivery created with Uber)
3. **Preparing** (courier en route to restaurant)
4. **Ready** (courier picked up order)
5. **Out for Delivery** (courier en route to customer)
6. **Delivered** (order completed)

### WhatsApp Notifications Sent

**To Customer**:
- ✅ Order confirmed (after payment)
- ✅ Delivery confirmed (Uber accepts delivery)
- ✅ Courier en route to restaurant
- ✅ Order picked up
- ✅ Out for delivery
- ✅ Delivered

**To Merchant** (+1 773 217 0707):
- ✅ New order received
- ✅ All delivery status updates above

## Troubleshooting

### Order Status Not Progressing

**Symptoms**: Order stays at "Confirmed" and never moves to "Preparing"

**Possible Causes**:

1. **Webhook not configured in Uber Direct Dashboard**
   - Solution: Follow "Configure Webhook" section above

2. **Wrong webhook URL**
   - Check your Supabase project ID is correct
   - Verify the URL is publicly accessible

3. **Webhook signature verification failing**
   - Check `UBER_WEBHOOK_SIGNING_KEY` is set correctly
   - Check Edge Function logs for signature errors

4. **Edge Function not deployed**
   ```bash
   npx supabase functions deploy market-server
   ```

### WhatsApp Not Sending

**Symptoms**: No WhatsApp messages being sent

**Possible Causes**:

1. **Twilio credentials not set**
   - Verify all Twilio secrets are set correctly

2. **Phone number not WhatsApp-enabled**
   - Verify your Twilio number is WhatsApp-enabled
   - Check Twilio Console → Messaging → WhatsApp

3. **Recipient not opted in**
   - Recipients must send `join [keyword]` to your number first
   - Check opt-in status in Twilio Console

4. **Phone number format incorrect**
   - Must be E.164 format with country code
   - Use `+17732170707` not `773 217 0707`

### SMS Being Sent Instead of WhatsApp

**Symptoms**: Receiving SMS messages instead of WhatsApp

**Problem**: The code has been updated to use WhatsApp-only. This should not happen.

**Solution**:
1. Redeploy the Edge Functions:
   ```bash
   npx supabase functions deploy market-server
   ```

2. Check the code is using `useWhatsApp: true`:
   - [uber-webhooks.ts:244](supabase/functions/market-server/uber-webhooks.ts#L244)
   - [index.ts:1357](supabase/functions/market-server/index.ts#L1357)
   - [index.ts:1375](supabase/functions/market-server/index.ts#L1375)

## Deployment

After configuring all secrets and webhooks:

```bash
# Deploy the Edge Function
npx supabase functions deploy market-server

# Verify secrets are set
npx supabase secrets list

# Test with a real order
# Check logs
npx supabase functions logs market-server --tail
```

## Security Notes

- ✅ All webhook requests are signature-verified
- ✅ Twilio API credentials are stored as secrets, not in code
- ✅ Uber Direct webhook signing key is validated
- ✅ Phone numbers are sanitized and validated

## Support

If you encounter issues:

1. Check Edge Function logs:
   ```bash
   npx supabase functions logs market-server --tail
   ```

2. Verify secrets are set:
   ```bash
   npx supabase secrets list
   ```

3. Test Uber webhook manually:
   - Create test delivery in Uber Direct Dashboard
   - Watch for webhook events in logs

4. Test WhatsApp:
   - Send test message via Twilio Console
   - Verify recipient has opted in

## Reference Links

- [Twilio WhatsApp API](https://www.twilio.com/docs/whatsapp/api)
- [Uber Direct Webhooks](https://developer.uber.com/docs/deliveries/guides/webhooks-overview)
- [Uber Direct API](https://developer.uber.com/docs/deliveries/api-reference/daas)
- [Supabase Edge Functions](https://supabase.com/docs/guides/functions)
