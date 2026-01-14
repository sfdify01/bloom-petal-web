# GitHub Secrets Setup Guide

This guide explains how to configure GitHub repository secrets for the Test and Production environments.

## How to Add Secrets to GitHub

1. Go to your GitHub repository
2. Click on **Settings** → **Secrets and variables** → **Actions**
3. Click **New repository secret**
4. Enter the secret name and value
5. Click **Add secret**

---

## Required Secrets for TEST Environment

⚠️ **IMPORTANT**: These are the NEW test credentials that must be configured for `test.shahirizadameatmarket.com` to work properly.

### Test Supabase Credentials
```
TEST_SUPABASE_URL
Value: https://pbzpqsdjaiynrpjpubai.supabase.co

TEST_SUPABASE_ANON_KEY
Value: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6InBienBxc2RqYWl5bnJwanB1YmFpIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NjM4MDY3MTcsImV4cCI6MjA3OTM4MjcxN30.-ZXPGMQp_PwTLaUa93l_qIYUpGbQlvN6Ti1mcBuKs4s
```

### Test Stripe Credentials (SFDIFY LLC Test Account)
```
TEST_STRIPE_PUBLISHABLE_KEY
Value: pk_test_51SRzM4CkkCHpKqhbKKugUXY4Sknr0mgydwzKFZk7WDVH0gzMsLpg1VME5OBtSBoxssqiAzmoViv8R1pVtG9vNUcj00OP7e9WX5

TEST_STRIPE_SECRET_KEY
Value: sk_test_51SRzM4CkkCHpKqhbm1YMAXrvh6VxTSqI3W2wmQiSsMGhGvQ2cJ6ltzrdGzFNd6Y4wYokflUyhiftbLrDFhBG09TN007ZvAvKyy

TEST_STRIPE_CONNECT_ACCOUNT_ID
Value: acct_1SSF91CkkC486fCc
```

### Test Uber Direct Credentials (SFDIFY LLC Test App)
```
TEST_UBER_CUSTOMER_ID
Value: 4a48c1e1-19b6-59a6-8e08-13c63435b98e

TEST_UBER_CLIENT_ID
Value: FU2pZGrRaGBRv11sYHkvVPmeMs8wF8Fw

TEST_UBER_CLIENT_SECRET
Value: 7lV-6DzXM83Q28W6np0PrFY5-8SMiBPs6eE9tSV4
```

---

## Required Secrets for PRODUCTION Environment

⚠️ **DO NOT MODIFY** - Production is working correctly. Only add the new `PROD_STRIPE_CONNECT_ACCOUNT_ID` if missing.

### Production Supabase Credentials
```
PROD_SUPABASE_URL
Value: https://cdfllxxtgguyveowmdis.supabase.co

PROD_SUPABASE_ANON_KEY
Value: [Your production Supabase anon key]
```

### Production Stripe Credentials
```
PROD_STRIPE_PUBLISHABLE_KEY
Value: [Your production Stripe publishable key]

PROD_STRIPE_SECRET_KEY
Value: [Your production Stripe secret key]

PROD_STRIPE_CONNECT_ACCOUNT_ID
Value: [Your production Stripe Connect account ID - ADD THIS IF MISSING]
```

### Production Uber Direct Credentials
```
PROD_UBER_CUSTOMER_ID
Value: [Your production Uber Direct customer ID]

PROD_UBER_CLIENT_ID
Value: [Your production Uber Direct client ID]

PROD_UBER_CLIENT_SECRET
Value: [Your production Uber Direct client secret]
```

---

## Shared Secrets (Both Environments)

These secrets are shared between test and production environments:

```
GOOGLE_MAPS_API_KEY
Value: AIzaSyBSszbH3-vQzvriJd8S_4c4AM3TxbIKwEs

INSTAGRAM_ACCESS_TOKEN
Value: [Your Instagram access token]

FIREBASE_SERVICE_ACCOUNT_SHAHIRIZADA_FRESH_MARKET
Value: [Your Firebase service account JSON]
```

---

## Quick Setup Script

You can use the GitHub CLI to set these secrets quickly:

### Test Environment Secrets
```bash
gh secret set TEST_SUPABASE_URL --body "https://pbzpqsdjaiynrpjpubai.supabase.co"
gh secret set TEST_SUPABASE_ANON_KEY --body "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6InBienBxc2RqYWl5bnJwanB1YmFpIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NjM4MDY3MTcsImV4cCI6MjA3OTM4MjcxN30.-ZXPGMQp_PwTLaUa93l_qIYUpGbQlvN6Ti1mcBuKs4s"

gh secret set TEST_STRIPE_PUBLISHABLE_KEY --body "pk_test_51SRzM4CkkCHpKqhbKKugUXY4Sknr0mgydwzKFZk7WDVH0gzMsLpg1VME5OBtSBoxssqiAzmoViv8R1pVtG9vNUcj00OP7e9WX5"
gh secret set TEST_STRIPE_SECRET_KEY --body "sk_test_51SRzM4CkkCHpKqhbm1YMAXrvh6VxTSqI3W2wmQiSsMGhGvQ2cJ6ltzrdGzFNd6Y4wYokflUyhiftbLrDFhBG09TN007ZvAvKyy"
gh secret set TEST_STRIPE_CONNECT_ACCOUNT_ID --body "acct_1SSF91CkkC486fCc"

gh secret set TEST_UBER_CUSTOMER_ID --body "4a48c1e1-19b6-59a6-8e08-13c63435b98e"
gh secret set TEST_UBER_CLIENT_ID --body "FU2pZGrRaGBRv11sYHkvVPmeMs8wF8Fw"
gh secret set TEST_UBER_CLIENT_SECRET --body "7lV-6DzXM83Q28W6np0PrFY5-8SMiBPs6eE9tSV4"
```

---

## Verification

After setting up the secrets, verify they're correctly configured:

```bash
# List all secrets (values are hidden)
gh secret list

# You should see:
# TEST_SUPABASE_URL
# TEST_SUPABASE_ANON_KEY
# TEST_STRIPE_PUBLISHABLE_KEY
# TEST_STRIPE_SECRET_KEY
# TEST_STRIPE_CONNECT_ACCOUNT_ID
# TEST_UBER_CUSTOMER_ID
# TEST_UBER_CLIENT_ID
# TEST_UBER_CLIENT_SECRET
# PROD_SUPABASE_URL
# PROD_SUPABASE_ANON_KEY
# PROD_STRIPE_PUBLISHABLE_KEY
# PROD_STRIPE_SECRET_KEY
# PROD_STRIPE_CONNECT_ACCOUNT_ID
# PROD_UBER_CUSTOMER_ID
# PROD_UBER_CLIENT_ID
# PROD_UBER_CLIENT_SECRET
# GOOGLE_MAPS_API_KEY
# INSTAGRAM_ACCESS_TOKEN
# FIREBASE_SERVICE_ACCOUNT_SHAHIRIZADA_FRESH_MARKET
```

---

## Environment File Summary

The repository now has properly configured environment files:

- **`.env`** - Local development (uses production Supabase)
- **`.env.test`** - Test environment configuration ✅ UPDATED WITH NEW KEYS
- **`.env.production`** - Production environment configuration (DO NOT MODIFY)

---

## Deployment Workflow

The GitHub Actions workflow will:

1. **Production Deployment** (on push to `main`):
   - Uses `PROD_*` secrets
   - Deploys to `shahirizadameatmarket.com`

2. **Test Deployment** (on push to `main` or `test`):
   - Uses `TEST_*` secrets ✅ NOW USES CORRECT TEST KEYS
   - Deploys to `test.shahirizadameatmarket.com`

3. **Preview Deployment** (on pull requests):
   - Uses `TEST_*` secrets
   - Deploys to preview channel

---

## Security Notes

⚠️ **IMPORTANT**:
- Never commit `.env` files to Git (they're in `.gitignore`)
- Rotate production keys if they're ever exposed
- Test keys are safe to use for development and testing
- Stripe test keys start with `pk_test_` and `sk_test_`
- Production keys start with `pk_live_` and `sk_live_`

---

## Troubleshooting

### Test Environment Not Working?
1. Verify all `TEST_*` secrets are set in GitHub
2. Check that the secrets match the values in .env.test
3. Trigger a new deployment to test environment
4. Check GitHub Actions logs for any errors

### How to Trigger Test Deployment Manually?
1. Go to **Actions** tab in GitHub
2. Select **Deploy to Firebase Hosting** workflow
3. Click **Run workflow**
4. Select **test** environment
5. Click **Run workflow**

---

## Contact

For issues or questions about environment configuration:
- Open an issue in this repository
- Contact: info@sfdify.com
