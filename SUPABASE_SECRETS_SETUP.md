# Supabase Edge Function Secrets Setup Guide

This guide explains how to configure Supabase Edge Function secrets for the Test and Production environments.

## Overview

Supabase Edge Functions (like `market-server`) need access to environment variables for:
- Stripe API (payment processing)
- Uber Direct API (delivery management)
- Service credentials

These secrets must be set separately for each Supabase project:
- **Production**: `cdfllxxtgguyveowmdis` → shahirizadameatmarket.com
- **Test**: `pbzpqsdjaiynrpjpubai` → test.shahirizadameatmarket.com

---

## Setting Secrets via Supabase CLI

### Prerequisites
```bash
# Install Supabase CLI if needed
npm install -g supabase

# Login to Supabase
npx supabase login
```

---

## TEST Environment Secrets

### Link to Test Project First
```bash
# Link to the test Supabase project
npx supabase link --project-ref pbzpqsdjaiynrpjpubai
```

### Set Test Stripe Secrets
```bash
# Stripe Test Keys (SFDIFY LLC Test Account)
npx supabase secrets set \
  STRIPE_SECRET_KEY="sk_test_51SRzM4CkkCHpKqhbm1YMAXrvh6VxTSqI3W2wmQiSsMGhGvQ2cJ6ltzrdGzFNd6Y4wYokflUyhiftbLrDFhBG09TN007ZvAvKyy" \
  STRIPE_PUBLISHABLE_KEY="pk_test_51SRzM4CkkCHpKqhbKKugUXY4Sknr0mgydwzKFZk7WDVH0gzMsLpg1VME5OBtSBoxssqiAzmoViv8R1pVtG9vNUcj00OP7e9WX5" \
  STRIPE_CONNECT_ACCOUNT_ID="acct_1SSF91CkkC486fCc" \
  --project-ref pbzpqsdjaiynrpjpubai
```

### Set Test Uber Direct Secrets
```bash
# Uber Direct Test Keys (SFDIFY LLC Test App)
npx supabase secrets set \
  UBER_DIRECT_CUSTOMER_ID="4a48c1e1-19b6-59a6-8e08-13c63435b98e" \
  UBER_DIRECT_CLIENT_ID="FU2pZGrRaGBRv11sYHkvVPmeMs8wF8Fw" \
  UBER_DIRECT_CLIENT_SECRET="7lV-6DzXM83Q28W6np0PrFY5-8SMiBPs6eE9tSV4" \
  --project-ref pbzpqsdjaiynrpjpubai

# Set backwards-compatible fallback variables
npx supabase secrets set \
  UBER_CUSTOMER_ID="4a48c1e1-19b6-59a6-8e08-13c63435b98e" \
  UBER_CLIENT_ID="FU2pZGrRaGBRv11sYHkvVPmeMs8wF8Fw" \
  UBER_CLIENT_SECRET="7lV-6DzXM83Q28W6np0PrFY5-8SMiBPs6eE9tSV4" \
  --project-ref pbzpqsdjaiynrpjpubai
```

### Verify Test Secrets
```bash
# List all secrets (values are redacted)
npx supabase secrets list --project-ref pbzpqsdjaiynrpjpubai
```

---

## PRODUCTION Environment Secrets

⚠️ **CAUTION**: Only update production if you know what you're doing. Production is currently working.

### Link to Production Project
```bash
# Link to the production Supabase project
npx supabase link --project-ref cdfllxxtgguyveowmdis
```

### Set Production Stripe Secrets (if needed)
```bash
# Only run this if you need to add/update production credentials
npx supabase secrets set \
  STRIPE_SECRET_KEY="[your_production_stripe_secret_key]" \
  STRIPE_PUBLISHABLE_KEY="[your_production_stripe_publishable_key]" \
  STRIPE_CONNECT_ACCOUNT_ID="[your_production_stripe_connect_account_id]" \
  --project-ref cdfllxxtgguyveowmdis
```

### Set Production Uber Direct Secrets (if needed)
```bash
# Only run this if you need to add/update production credentials
npx supabase secrets set \
  UBER_DIRECT_CUSTOMER_ID="[your_production_uber_customer_id]" \
  UBER_DIRECT_CLIENT_ID="[your_production_uber_client_id]" \
  UBER_DIRECT_CLIENT_SECRET="[your_production_uber_client_secret]" \
  --project-ref cdfllxxtgguyveowmdis

# Set backwards-compatible fallback variables
npx supabase secrets set \
  UBER_CUSTOMER_ID="[your_production_uber_customer_id]" \
  UBER_CLIENT_ID="[your_production_uber_client_id]" \
  UBER_CLIENT_SECRET="[your_production_uber_client_secret]" \
  --project-ref cdfllxxtgguyveowmdis
```

### Verify Production Secrets
```bash
# List all secrets (values are redacted)
npx supabase secrets list --project-ref cdfllxxtgguyveowmdis
```

---

## Alternative: Setting Secrets via Supabase Dashboard

If you prefer to use the web interface:

### For Test Environment (pbzpqsdjaiynrpjpubai)
1. Go to: https://supabase.com/dashboard/project/pbzpqsdjaiynrpjpubai
2. Navigate to: **Settings** → **Edge Functions** → **Secrets**
3. Click **Add Secret**
4. Add each secret one by one:

**Stripe Secrets:**
- Name: `STRIPE_SECRET_KEY`
  Value: `sk_test_51SRzM4CkkCHpKqhbm1YMAXrvh6VxTSqI3W2wmQiSsMGhGvQ2cJ6ltzrdGzFNd6Y4wYokflUyhiftbLrDFhBG09TN007ZvAvKyy`

- Name: `STRIPE_PUBLISHABLE_KEY`
  Value: `pk_test_51SRzM4CkkCHpKqhbKKugUXY4Sknr0mgydwzKFZk7WDVH0gzMsLpg1VME5OBtSBoxssqiAzmoViv8R1pVtG9vNUcj00OP7e9WX5`

- Name: `STRIPE_CONNECT_ACCOUNT_ID`
  Value: `acct_1SSF91CkkC486fCc`

**Uber Direct Secrets:**
- Name: `UBER_DIRECT_CUSTOMER_ID`
  Value: `4a48c1e1-19b6-59a6-8e08-13c63435b98e`

- Name: `UBER_DIRECT_CLIENT_ID`
  Value: `FU2pZGrRaGBRv11sYHkvVPmeMs8wF8Fw`

- Name: `UBER_DIRECT_CLIENT_SECRET`
  Value: `7lV-6DzXM83Q28W6np0PrFY5-8SMiBPs6eE9tSV4`

**Backwards-Compatible Fallbacks:**
- Name: `UBER_CUSTOMER_ID`
  Value: `4a48c1e1-19b6-59a6-8e08-13c63435b98e`

- Name: `UBER_CLIENT_ID`
  Value: `FU2pZGrRaGBRv11sYHkvVPmeMs8wF8Fw`

- Name: `UBER_CLIENT_SECRET`
  Value: `7lV-6DzXM83Q28W6np0PrFY5-8SMiBPs6eE9tSV4`

### For Production Environment (cdfllxxtgguyveowmdis)
1. Go to: https://supabase.com/dashboard/project/cdfllxxtgguyveowmdis
2. Navigate to: **Settings** → **Edge Functions** → **Secrets**
3. Add production secrets (only if needed)

---

## Deploying Edge Functions After Setting Secrets

Once secrets are set, you may need to redeploy the edge functions for changes to take effect:

### Deploy to Test Environment
```bash
# Link to test project
npx supabase link --project-ref pbzpqsdjaiynrpjpubai

# Deploy functions
npx supabase functions deploy market-server --project-ref pbzpqsdjaiynrpjpubai
```

### Deploy to Production Environment
```bash
# Link to production project
npx supabase link --project-ref cdfllxxtgguyveowmdis

# Deploy functions
npx supabase functions deploy market-server --project-ref cdfllxxtgguyveowmdis
```

---

## How Edge Functions Access Secrets

The edge functions automatically read secrets using `Deno.env.get()`:

```typescript
// Example from supabase/functions/market-server/stripe.ts
const secretKey = Deno.env.get("STRIPE_SECRET_KEY");
const stripe = new Stripe(secretKey, { apiVersion: "2023-10-16" });

// Example from supabase/functions/market-server/uber.ts
const UBER_CUSTOMER_ID = Deno.env.get("UBER_DIRECT_CUSTOMER_ID") || 
                         Deno.env.get("UBER_CUSTOMER_ID");
const UBER_CLIENT_ID = Deno.env.get("UBER_DIRECT_CLIENT_ID") || 
                       Deno.env.get("UBER_CLIENT_ID");
const UBER_CLIENT_SECRET = Deno.env.get("UBER_DIRECT_CLIENT_SECRET") || 
                           Deno.env.get("UBER_CLIENT_SECRET");
```

The code supports both `UBER_DIRECT_*` and `UBER_*` variable names for backwards compatibility.

---

## Verification

### Test the Edge Function Endpoint

#### Test Environment
```bash
# Test that the edge function can access secrets properly
curl -X POST https://pbzpqsdjaiynrpjpubai.supabase.co/functions/v1/market-server/health \
  -H "Content-Type: application/json"
```

#### Production Environment
```bash
# Test production (only if needed)
curl -X POST https://cdfllxxtgguyveowmdis.supabase.co/functions/v1/market-server/health \
  -H "Content-Type: application/json"
```

---

## Environment Summary

| Environment | Project ID | Edge Function URL | Frontend URL |
|------------|------------|-------------------|--------------|
| **Test** | `pbzpqsdjaiynrpjpubai` | `https://pbzpqsdjaiynrpjpubai.supabase.co/functions/v1/market-server` | `https://test.shahirizadameatmarket.com` |
| **Production** | `cdfllxxtgguyveowmdis` | `https://cdfllxxtgguyveowmdis.supabase.co/functions/v1/market-server` | `https://shahirizadameatmarket.com` |

---

## Troubleshooting

### Secrets Not Working?
1. Verify secrets are set: `npx supabase secrets list --project-ref [PROJECT_ID]`
2. Redeploy the edge function: `npx supabase functions deploy market-server --project-ref [PROJECT_ID]`
3. Check edge function logs in Supabase dashboard
4. Verify the frontend is pointing to the correct Supabase URL

### "Uber Direct environment variables are not fully configured" Warning
This means the edge function can't find the Uber credentials. Make sure you set:
- `UBER_DIRECT_CUSTOMER_ID` (or `UBER_CUSTOMER_ID`)
- `UBER_DIRECT_CLIENT_ID` (or `UBER_CLIENT_ID`)
- `UBER_DIRECT_CLIENT_SECRET` (or `UBER_CLIENT_SECRET`)

### Stripe Errors in Checkout
Verify that `STRIPE_SECRET_KEY` is set correctly and starts with `sk_test_` for test or `sk_live_` for production.

---

## Quick Commands Reference

```bash
# List secrets for test environment
npx supabase secrets list --project-ref pbzpqsdjaiynrpjpubai

# List secrets for production environment
npx supabase secrets list --project-ref cdfllxxtgguyveowmdis

# Delete a secret (if needed)
npx supabase secrets unset SECRET_NAME --project-ref PROJECT_ID

# View edge function logs (test)
npx supabase functions logs market-server --project-ref pbzpqsdjaiynrpjpubai

# View edge function logs (production)
npx supabase functions logs market-server --project-ref cdfllxxtgguyveowmdis
```

---

## Security Best Practices

1. **Never commit secrets to Git** - Always use Supabase CLI or dashboard
2. **Use test keys in test environment** - Keys starting with `pk_test_` and `sk_test_`
3. **Rotate production keys if exposed** - If you accidentally expose keys, rotate them immediately
4. **Limit API key permissions** - Use restricted Stripe and Uber keys when possible
5. **Monitor API usage** - Check Stripe and Uber dashboards for unusual activity

---

## Related Documentation

- [GITHUB_SECRETS_SETUP.md](GITHUB_SECRETS_SETUP.md) - For frontend GitHub Actions secrets
- [.env.test](.env.test) - Frontend test environment configuration
- [supabase/.env.local](supabase/.env.local) - Local development edge function secrets (production)

---

## Contact

For issues or questions:
- Open an issue in this repository
- Contact: info@sfdify.com
