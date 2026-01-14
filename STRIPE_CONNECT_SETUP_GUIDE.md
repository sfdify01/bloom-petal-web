# Stripe Connect Setup Guide

## Overview

Your Stripe Connect integration is now **fully implemented** with:

✅ **Destination Charges Pattern** - Platform collects payment, transfers to merchant
✅ **Webhooks Handler** - Automatic payment event processing
✅ **Account Onboarding** - Complete merchant onboarding flow
✅ **Account Management API** - Create, update, and manage Connect accounts
✅ **Application Fees** - 1% platform fee (configurable per tenant)

---

## Architecture

### Payment Flow (Destination Charges)

```
Customer → Platform (Your App) → Stripe Connect → Merchant Account
                ↓
          Application Fee (1%)
```

1. **Customer pays** through your checkout
2. **Platform collects** payment (you bear dispute liability)
3. **Funds transfer** to merchant's Connect account automatically
4. **Platform takes fee** (1% = 100 basis points)
5. **Merchant appears** on customer's credit card statement (via `on_behalf_of`)

**Why Destination Charges?**
- Recommended by Stripe for marketplaces
- Platform controls payment experience
- Merchant account appears on statements
- Automatic fund transfers
- Lower liability for merchants

---

## Quick Start

### 1. Get Your Stripe Keys

Visit: https://dashboard.stripe.com/apikeys

```bash
# Test mode keys
STRIPE_SECRET_KEY=sk_test_xxxxx
```

### 2. Configure Webhooks

Visit: https://dashboard.stripe.com/webhooks

**Endpoint URL:**
```
https://[your-project].supabase.co/market-server/webhooks/stripe
```

**Events to Enable:**
- `payment_intent.succeeded`
- `payment_intent.payment_failed`
- `payment_intent.canceled`
- `charge.refunded`
- `charge.dispute.created`
- `account.updated`
- `account.application.deauthorized`

**Get Webhook Secret:**
```bash
STRIPE_WEBHOOK_SECRET=whsec_xxxxx
```

### 3. Set Environment Variables

In Supabase Dashboard → Project Settings → Edge Functions:

```bash
STRIPE_SECRET_KEY=sk_test_xxxxx
STRIPE_WEBHOOK_SECRET=whsec_xxxxx
```

Or locally in `supabase/.env.local`:

```bash
STRIPE_SECRET_KEY=sk_test_xxxxx
STRIPE_WEBHOOK_SECRET=whsec_xxxxx
```

### 4. Your Connect Account ID

Your merchant Connect account is already configured:
```
acct_1SRs0KELeuKYRuTW
```

This is stored in the database (`tenants.stripe_connect_account_id`).

---

## API Endpoints

### Webhooks

#### POST `/market-server/webhooks/stripe`
Receives Stripe webhook events

**Headers:**
- `stripe-signature` (provided by Stripe)

**Handled Events:**
- ✅ Payment succeeded → Updates order to "paid"
- ✅ Payment failed → Marks order as "failed"
- ✅ Payment canceled → Marks order as "canceled"
- ✅ Charge refunded → Updates payment status to "refunded"
- ✅ Dispute created → Logs dispute for review
- ✅ Account updated → Syncs Connect account capabilities
- ✅ Account deauthorized → Disables ordering for tenant

---

### Connect Account Management

#### POST `/market-server/connect/accounts`
Create a new Connect account for a merchant

**Auth:** Requires admin session

**Body:**
```json
{
  "email": "merchant@example.com",
  "country": "US",
  "businessName": "Shahirizada Fresh Market",
  "type": "express"
}
```

**Response:**
```json
{
  "account": {
    "id": "acct_xxxxx",
    "type": "express",
    "email": "merchant@example.com",
    "country": "US",
    "chargesEnabled": false,
    "payoutsEnabled": false,
    "canAcceptPayments": false,
    "requiresAction": true,
    "message": "Account cannot accept payments yet"
  }
}
```

**Account Types:**
- **express** (recommended): Fastest onboarding, Stripe handles compliance
- **standard**: Full Stripe dashboard access, independent relationship
- **custom**: Most control for platform, most liability

---

#### POST `/market-server/connect/account-links`
Create an onboarding link for a merchant

**Auth:** Requires admin session

**Body:**
```json
{
  "accountId": "acct_xxxxx",
  "refreshUrl": "https://your-app.com/connect/refresh",
  "returnUrl": "https://your-app.com/connect/return"
}
```

**Response:**
```json
{
  "url": "https://connect.stripe.com/setup/...",
  "expiresAt": 1234567890
}
```

**Usage:**
1. Create account link
2. Redirect merchant to `url`
3. Merchant completes onboarding (business info, bank account, ID verification)
4. Stripe redirects to `returnUrl` when complete
5. If they need to come back later, use `refreshUrl`

**Link expires in ~5 minutes**

---

#### GET `/market-server/connect/accounts/:accountId`
Get Connect account details

**Auth:** Requires admin session

**Response:**
```json
{
  "account": {
    "id": "acct_xxxxx",
    "type": "express",
    "email": "merchant@example.com",
    "country": "US",
    "businessProfile": {
      "name": "Shahirizada Fresh Market",
      "url": null
    },
    "chargesEnabled": true,
    "payoutsEnabled": true,
    "capabilities": {
      "card_payments": "active",
      "transfers": "active"
    },
    "requirements": {
      "currently_due": [],
      "eventually_due": [],
      "pending_verification": []
    },
    "isReady": true,
    "canAcceptPayments": true,
    "canReceivePayouts": true,
    "requiresAction": false,
    "pendingVerification": false,
    "message": "Account is active and ready"
  }
}
```

---

#### POST `/market-server/connect/login-links`
Create a login link for Express accounts (access limited dashboard)

**Auth:** Requires admin session

**Body:**
```json
{
  "accountId": "acct_xxxxx"
}
```

**Response:**
```json
{
  "url": "https://connect.stripe.com/express_login/..."
}
```

**Link expires in ~5 minutes**

---

#### GET `/market-server/connect/status`
Get current tenant's Connect account status

**Auth:** Public (no auth required)

**Response:**
```json
{
  "connected": true,
  "accountId": "acct_1SRs0KELeuKYRuTW",
  "canAcceptPayments": true,
  "canReceivePayouts": true,
  "requiresAction": false,
  "pendingVerification": false,
  "message": "Account is active and ready",
  "capabilities": {
    "card_payments": "active",
    "transfers": "active"
  },
  "requirements": {
    "currentlyDue": [],
    "eventuallyDue": [],
    "pendingVerification": []
  }
}
```

---

## Testing Webhooks Locally

### Using Stripe CLI

1. **Install Stripe CLI:**
   ```bash
   brew install stripe/stripe-cli/stripe
   # or download from https://stripe.com/docs/stripe-cli
   ```

2. **Login:**
   ```bash
   stripe login
   ```

3. **Forward webhooks to local Edge Function:**
   ```bash
   stripe listen --forward-to http://localhost:54321/market-server/webhooks/stripe
   ```

4. **Get webhook signing secret:**
   ```
   > Ready! Your webhook signing secret is whsec_xxxxx
   ```

5. **Add to `.env.local`:**
   ```bash
   STRIPE_WEBHOOK_SECRET=whsec_xxxxx
   ```

6. **Trigger test events:**
   ```bash
   stripe trigger payment_intent.succeeded
   stripe trigger payment_intent.payment_failed
   stripe trigger charge.refunded
   ```

---

## Complete Onboarding Flow Example

### Scenario: Onboard a new merchant

```bash
# 1. Create Connect account
curl -X POST https://your-project.supabase.co/market-server/connect/accounts \
  -H "Cookie: admin_session=YOUR_SESSION" \
  -H "Content-Type: application/json" \
  -d '{
    "email": "merchant@example.com",
    "country": "US",
    "businessName": "New Restaurant",
    "type": "express"
  }'

# Response: { "account": { "id": "acct_new123", ... } }

# 2. Create onboarding link
curl -X POST https://your-project.supabase.co/market-server/connect/account-links \
  -H "Cookie: admin_session=YOUR_SESSION" \
  -H "Content-Type: application/json" \
  -d '{
    "accountId": "acct_new123",
    "refreshUrl": "https://your-app.com/connect/refresh",
    "returnUrl": "https://your-app.com/connect/success"
  }'

# Response: { "url": "https://connect.stripe.com/setup/...", "expiresAt": ... }

# 3. Redirect merchant to the URL
# Merchant completes onboarding on Stripe's hosted page

# 4. Check account status
curl https://your-project.supabase.co/market-server/connect/accounts/acct_new123 \
  -H "Cookie: admin_session=YOUR_SESSION"

# 5. Update tenant with new Connect account ID
# In Supabase SQL editor:
UPDATE tenants
SET stripe_connect_account_id = 'acct_new123'
WHERE slug = 'your-tenant-slug';
```

---

## Payment Flow with Connect

### When a customer places an order:

1. **Frontend calls** `/market-server/payments/intent`
   - Creates PaymentIntent with destination charges
   - Includes `transfer_data: { destination: acct_xxx }`
   - Includes `on_behalf_of: acct_xxx`
   - Includes `application_fee_amount: 1%`

2. **Frontend displays** Stripe Payment Element
   - Customer enters card details
   - Stripe handles PCI compliance

3. **Frontend confirms payment** with `stripe.confirmPayment()`
   - Payment processed immediately
   - Funds held by platform

4. **Webhook fires** `payment_intent.succeeded`
   - Updates order status to "paid"
   - Adds order event "Payment confirmed"
   - Funds automatically transfer to merchant

5. **Merchant receives payout** (T+2 days for US)
   - Minus 1% application fee
   - Via their bank account configured in Connect onboarding

---

## Application Fee Structure

**Default:** 1% (100 basis points)

**Configured in database:**
```sql
SELECT stripe_application_fee_bps FROM tenants WHERE slug = 'shahirizada';
-- Returns: 100 (= 1%)
```

**To change fee:**
```sql
UPDATE tenants
SET stripe_application_fee_bps = 150  -- 1.5%
WHERE slug = 'shahirizada';
```

**Fee calculation in code:**
```typescript
const applicationFee = Math.round(
  (totalAmount * stripe_application_fee_bps) / 10000
);
```

**Example:**
- Order total: $100.00
- Application fee (1%): $1.00
- Merchant receives: $99.00 (minus Stripe processing fees)
- Platform receives: $1.00

---

## Monitoring & Debugging

### Check webhook delivery

Visit: https://dashboard.stripe.com/webhooks

- See all webhook events
- View delivery attempts
- Retry failed webhooks
- View request/response logs

### Check Connect account status

```bash
# Via API
curl https://your-project.supabase.co/market-server/connect/status

# Via Stripe Dashboard
https://dashboard.stripe.com/connect/accounts
```

### View payments

```bash
# All payments
https://dashboard.stripe.com/payments

# Connect payments only
https://dashboard.stripe.com/connect/transfers
```

### Check logs

```bash
# Local development
supabase functions serve --inspect-mode brk

# Production (Supabase Dashboard)
Edge Functions → market-server → Logs
```

---

## Security Best Practices

### ✅ Implemented

- ✅ Webhook signature verification (prevents spoofing)
- ✅ Payment amount validation (prevents tampering)
- ✅ Admin-only Connect management endpoints
- ✅ HTTPS-only webhooks
- ✅ Connect account ID stored in database
- ✅ Application fee validated server-side

### 🔐 Additional Recommendations

1. **Use separate keys for test/live:**
   - Test: `sk_test_xxx`
   - Live: `sk_live_xxx`

2. **Rotate webhook secrets periodically**

3. **Monitor for disputes:**
   - Set up alerts for `charge.dispute.created`
   - Respond within 7 days

4. **Verify Connect account before first payment:**
   ```typescript
   const account = await stripe.accounts.retrieve(accountId);
   if (!account.charges_enabled) {
     throw new Error("Account not ready");
   }
   ```

5. **Handle failed transfers:**
   - Monitor `transfer.failed` webhooks
   - Have fallback payment method

---

## Common Issues & Solutions

### Issue: "No Connect account configured"

**Solution:** Update tenant record:
```sql
UPDATE tenants
SET stripe_connect_account_id = 'acct_xxxxx'
WHERE slug = 'shahirizada';
```

---

### Issue: "Payment amount mismatch"

**Cause:** Frontend calculated different total than backend

**Solution:** Always create PaymentIntent on backend first, then use that amount on frontend

---

### Issue: "Account cannot accept payments yet"

**Cause:** Merchant hasn't completed onboarding

**Solution:**
1. Create account link
2. Send merchant to onboarding URL
3. Check `requirements.currently_due` for missing info

---

### Issue: Webhook signature verification failed

**Causes:**
- Wrong webhook secret
- Modified request body
- Replayed old webhook

**Solution:**
1. Get correct secret from Stripe Dashboard
2. Update environment variable
3. Ensure raw body is used (not parsed JSON)

---

## Production Checklist

Before going live:

- [ ] Switch to live Stripe keys (`sk_live_xxx`)
- [ ] Update webhook endpoint to production URL
- [ ] Configure webhook secret for live mode
- [ ] Verify Connect account is fully onboarded
- [ ] Test complete payment flow end-to-end
- [ ] Set up monitoring alerts
- [ ] Review payout schedule (daily/weekly/monthly)
- [ ] Confirm application fee percentage
- [ ] Test dispute handling process
- [ ] Review Stripe Connect terms of service
- [ ] Enable 2FA on Stripe account

---

## Resources

- **Stripe Connect Docs:** https://docs.stripe.com/connect
- **Destination Charges:** https://docs.stripe.com/connect/charges
- **Webhooks:** https://docs.stripe.com/webhooks
- **Account Capabilities:** https://docs.stripe.com/connect/capabilities
- **Testing:** https://docs.stripe.com/connect/testing
- **Stripe CLI:** https://docs.stripe.com/stripe-cli

---

## Support

**Stripe Support:** https://support.stripe.com/
**Stripe Dashboard:** https://dashboard.stripe.com/

**Your Implementation Files:**
- `supabase/functions/market-server/stripe.ts` - Payment Intents
- `supabase/functions/market-server/stripe-webhooks.ts` - Webhook handlers
- `supabase/functions/market-server/stripe-connect.ts` - Account management
- `supabase/functions/market-server/index.ts` - API routes

---

**Status:** ✅ Fully Implemented & Ready for Testing
