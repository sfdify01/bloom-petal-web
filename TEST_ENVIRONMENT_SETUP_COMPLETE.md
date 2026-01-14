# Test Environment Setup - Complete Guide

## Summary of Changes

✅ **All configuration files have been updated** to use the correct test keys for Stripe and Uber Direct.

### Files Updated

1. **[.env.test](.env.test)** ✅
   - Updated with SFDIFY LLC Test Stripe credentials
   - Updated with SFDIFY LLC Test Uber Direct credentials
   - Added Stripe Connect Account ID

2. **[.github/workflows/deploy-firebase.yml](.github/workflows/deploy-firebase.yml)** ✅
   - Added `VITE_STRIPE_CONNECT_ACCOUNT_ID` to all environments
   - Test deployment workflow ready to use new secrets

3. **[GITHUB_SECRETS_SETUP.md](GITHUB_SECRETS_SETUP.md)** ✅ NEW
   - Complete guide for setting GitHub repository secrets
   - Includes CLI commands for quick setup
   - Documents all required secrets for test and production

4. **[SUPABASE_SECRETS_SETUP.md](SUPABASE_SECRETS_SETUP.md)** ✅ NEW
   - Complete guide for setting Supabase Edge Function secrets
   - Includes CLI commands and dashboard instructions
   - Covers both test and production Supabase projects

---

## Test Environment Credentials (NEW)

### Stripe Test Account (SFDIFY LLC)
- **Publishable Key**: `pk_test_51SRzM4CkkCHpKqhbKKugUXY4Sknr0mgydwzKFZk7WDVH0gzMsLpg1VME5OBtSBoxssqiAzmoViv8R1pVtG9vNUcj00OP7e9WX5`
- **Secret Key**: `sk_test_51SRzM4CkkCHpKqhbm1YMAXrvh6VxTSqI3W2wmQiSsMGhGvQ2cJ6ltzrdGzFNd6Y4wYokflUyhiftbLrDFhBG09TN007ZvAvKyy`
- **Connect Account**: `acct_1SSF91CkkC486fCc`

### Uber Direct Test App (SFDIFY LLC)
- **Customer ID**: `4a48c1e1-19b6-59a6-8e08-13c63435b98e`
- **Client ID**: `FU2pZGrRaGBRv11sYHkvVPmeMs8wF8Fw`
- **Client Secret**: `7lV-6DzXM83Q28W6np0PrFY5-8SMiBPs6eE9tSV4`

### Supabase Test Project
- **Project ID**: `pbzpqsdjaiynrpjpubai`
- **URL**: `https://pbzpqsdjaiynrpjpubai.supabase.co`
- **Website**: `https://test.shahirizadameatmarket.com`

---

## Next Steps to Get Test Environment Working

### Step 1: Set GitHub Secrets (Required for Deployment)

You need to configure GitHub repository secrets so that GitHub Actions can deploy to the test environment.

**Option A: Using GitHub CLI (Fastest)**
```bash
cd /Users/berkay/projects/Shahirizada\ Meat\ Market

# Set all test secrets at once
gh secret set TEST_SUPABASE_URL --body "https://pbzpqsdjaiynrpjpubai.supabase.co"
gh secret set TEST_SUPABASE_ANON_KEY --body "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6InBienBxc2RqYWl5bnJwanB1YmFpIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NjM4MDY3MTcsImV4cCI6MjA3OTM4MjcxN30.-ZXPGMQp_PwTLaUa93l_qIYUpGbQlvN6Ti1mcBuKs4s"
gh secret set TEST_STRIPE_PUBLISHABLE_KEY --body "pk_test_51SRzM4CkkCHpKqhbKKugUXY4Sknr0mgydwzKFZk7WDVH0gzMsLpg1VME5OBtSBoxssqiAzmoViv8R1pVtG9vNUcj00OP7e9WX5"
gh secret set TEST_STRIPE_SECRET_KEY --body "sk_test_51SRzM4CkkCHpKqhbm1YMAXrvh6VxTSqI3W2wmQiSsMGhGvQ2cJ6ltzrdGzFNd6Y4wYokflUyhiftbLrDFhBG09TN007ZvAvKyy"
gh secret set TEST_STRIPE_CONNECT_ACCOUNT_ID --body "acct_1SSF91CkkC486fCc"
gh secret set TEST_UBER_CUSTOMER_ID --body "4a48c1e1-19b6-59a6-8e08-13c63435b98e"
gh secret set TEST_UBER_CLIENT_ID --body "FU2pZGrRaGBRv11sYHkvVPmeMs8wF8Fw"
gh secret set TEST_UBER_CLIENT_SECRET --body "7lV-6DzXM83Q28W6np0PrFY5-8SMiBPs6eE9tSV4"

# Verify secrets were set
gh secret list
```

**Option B: Using GitHub Web Interface**
1. Go to repository settings: https://github.com/[YOUR_USERNAME]/[REPO_NAME]/settings/secrets/actions
2. Click "New repository secret"
3. Add each secret from [GITHUB_SECRETS_SETUP.md](GITHUB_SECRETS_SETUP.md)

📖 **See [GITHUB_SECRETS_SETUP.md](GITHUB_SECRETS_SETUP.md) for detailed instructions**

---

### Step 2: Set Supabase Edge Function Secrets (Required for Backend)

The Supabase Edge Functions need access to Stripe and Uber Direct secrets.

**Option A: Using Supabase CLI (Fastest)**
```bash
cd /Users/berkay/projects/Shahirizada\ Meat\ Market

# Link to test project
npx supabase link --project-ref pbzpqsdjaiynrpjpubai

# Set all test secrets at once
npx supabase secrets set \
  STRIPE_SECRET_KEY="sk_test_51SRzM4CkkCHpKqhbm1YMAXrvh6VxTSqI3W2wmQiSsMGhGvQ2cJ6ltzrdGzFNd6Y4wYokflUyhiftbLrDFhBG09TN007ZvAvKyy" \
  STRIPE_PUBLISHABLE_KEY="pk_test_51SRzM4CkkCHpKqhbKKugUXY4Sknr0mgydwzKFZk7WDVH0gzMsLpg1VME5OBtSBoxssqiAzmoViv8R1pVtG9vNUcj00OP7e9WX5" \
  STRIPE_CONNECT_ACCOUNT_ID="acct_1SSF91CkkC486fCc" \
  UBER_DIRECT_CUSTOMER_ID="4a48c1e1-19b6-59a6-8e08-13c63435b98e" \
  UBER_DIRECT_CLIENT_ID="FU2pZGrRaGBRv11sYHkvVPmeMs8wF8Fw" \
  UBER_DIRECT_CLIENT_SECRET="7lV-6DzXM83Q28W6np0PrFY5-8SMiBPs6eE9tSV4" \
  UBER_CUSTOMER_ID="4a48c1e1-19b6-59a6-8e08-13c63435b98e" \
  UBER_CLIENT_ID="FU2pZGrRaGBRv11sYHkvVPmeMs8wF8Fw" \
  UBER_CLIENT_SECRET="7lV-6DzXM83Q28W6np0PrFY5-8SMiBPs6eE9tSV4" \
  --project-ref pbzpqsdjaiynrpjpubai

# Verify secrets were set
npx supabase secrets list --project-ref pbzpqsdjaiynrpjpubai
```

**Option B: Using Supabase Dashboard**
1. Go to: https://supabase.com/dashboard/project/pbzpqsdjaiynrpjpubai/settings/functions
2. Navigate to "Edge Functions" → "Secrets"
3. Add each secret from [SUPABASE_SECRETS_SETUP.md](SUPABASE_SECRETS_SETUP.md)

📖 **See [SUPABASE_SECRETS_SETUP.md](SUPABASE_SECRETS_SETUP.md) for detailed instructions**

---

### Step 3: Deploy Edge Functions to Test Environment (Optional)

If you've updated edge function code or just set secrets, redeploy:

```bash
cd /Users/berkay/projects/Shahirizada\ Meat\ Market

# Link to test project (if not already linked)
npx supabase link --project-ref pbzpqsdjaiynrpjpubai

# Deploy edge functions
npx supabase functions deploy market-server --project-ref pbzpqsdjaiynrpjpubai
```

---

### Step 4: Commit Changes and Push

Commit the configuration changes to Git:

```bash
cd /Users/berkay/projects/Shahirizada\ Meat\ Market

# Review changes
git status
git diff

# Stage changes
git add .env.test
git add .github/workflows/deploy-firebase.yml
git add GITHUB_SECRETS_SETUP.md
git add SUPABASE_SECRETS_SETUP.md
git add TEST_ENVIRONMENT_SETUP_COMPLETE.md

# Commit
git commit -m "Configure test environment with correct Stripe and Uber Direct test keys

- Updated .env.test with SFDIFY LLC test credentials
- Added STRIPE_CONNECT_ACCOUNT_ID to GitHub Actions workflow
- Created comprehensive documentation for GitHub and Supabase secrets
- Test environment now ready for deployment

Refs: Stripe Test Account (SFDIFY LLC), Uber Direct Test App"

# Push to GitHub
git push origin main
```

---

### Step 5: Deploy to Test Environment

**Option A: Automatic Deployment (Recommended)**
- Push to `main` or `test` branch
- GitHub Actions will automatically deploy to test environment
- Monitor deployment at: https://github.com/[YOUR_USERNAME]/[REPO_NAME]/actions

**Option B: Manual Deployment**
1. Go to: https://github.com/[YOUR_USERNAME]/[REPO_NAME]/actions
2. Select "Deploy to Firebase Hosting" workflow
3. Click "Run workflow"
4. Select **test** environment
5. Click "Run workflow"

---

### Step 6: Verify Test Environment is Working

#### Frontend Test
1. Visit: https://test.shahirizadameatmarket.com
2. Browse menu and add items to cart
3. Go to checkout
4. Test delivery address and payment (use Stripe test cards)

#### Backend Test (Edge Functions)
```bash
# Test health endpoint
curl -X POST https://pbzpqsdjaiynrpjpubai.supabase.co/functions/v1/market-server/health \
  -H "Content-Type: application/json"

# Should return: {"status":"ok","timestamp":"..."}
```

#### Stripe Test Cards
Use these test cards in the test environment:
- **Success**: `4242 4242 4242 4242` (any future expiry, any CVC)
- **Decline**: `4000 0000 0000 0002`
- **3D Secure**: `4000 0027 6000 3184`

---

## Troubleshooting

### Checkout Not Working?
1. ✅ Verify GitHub secrets are set (Step 1)
2. ✅ Verify Supabase secrets are set (Step 2)
3. ✅ Redeploy frontend via GitHub Actions
4. ✅ Redeploy edge functions via Supabase CLI
5. ✅ Check browser console for errors
6. ✅ Check Network tab for API calls

### Edge Function Errors?
```bash
# View edge function logs
npx supabase functions logs market-server --project-ref pbzpqsdjaiynrpjpubai

# Look for "Uber Direct environment variables are not fully configured" warnings
# This means Supabase secrets aren't set properly
```

### GitHub Actions Deployment Failing?
1. Check that all `TEST_*` secrets are set in GitHub
2. Verify secrets match values in [.env.test](.env.test)
3. Check Actions logs for specific errors
4. Ensure Firebase service account is valid

---

## Quick Reference

| Component | Location | Documentation |
|-----------|----------|---------------|
| Frontend Config | [.env.test](.env.test) | Local test environment variables |
| GitHub Actions | [deploy-firebase.yml](.github/workflows/deploy-firebase.yml) | CI/CD workflow |
| GitHub Secrets | GitHub Settings → Secrets | [GITHUB_SECRETS_SETUP.md](GITHUB_SECRETS_SETUP.md) |
| Supabase Secrets | Supabase Dashboard | [SUPABASE_SECRETS_SETUP.md](SUPABASE_SECRETS_SETUP.md) |
| Test Website | https://test.shahirizadameatmarket.com | Frontend |
| Test API | https://pbzpqsdjaiynrpjpubai.supabase.co/functions/v1/market-server | Edge Functions |

---

## Environment Comparison

| Aspect | Production | Test |
|--------|-----------|------|
| **Domain** | shahirizadameatmarket.com | test.shahirizadameatmarket.com |
| **Supabase** | cdfllxxtgguyveowmdis | pbzpqsdjaiynrpjpubai |
| **Stripe** | Live keys (sk_live_*) | Test keys (sk_test_*) ✅ |
| **Uber** | Production credentials | Test credentials ✅ |
| **Git Branch** | main | main or test |
| **Status** | ✅ Working (Don't touch!) | ⚙️ Needs secrets setup |

---

## What's Changed vs Old Configuration?

### OLD Test Keys (No longer used)
- ❌ Stripe: `pk_test_51SRyW32SElPthEc0...`
- ❌ Uber Customer ID: `6baa9c93-b017-4949-97e7-5d1ff71b5676`
- ❌ Uber Client ID: `uQ1MezhvCJ9aU2dB6eBK2bImAMWYkOBv`

### NEW Test Keys (Now in use)
- ✅ Stripe: `pk_test_51SRzM4CkkCHpKqhbKKugUXY4...` (SFDIFY LLC Account)
- ✅ Stripe Connect: `acct_1SSF91CkkC486fCc` (NEW - wasn't set before)
- ✅ Uber Customer ID: `4a48c1e1-19b6-59a6-8e08-13c63435b98e`
- ✅ Uber Client ID: `FU2pZGrRaGBRv11sYHkvVPmeMs8wF8Fw`

---

## Summary Checklist

Before test environment will work, complete these steps:

- [ ] Set GitHub repository secrets (see Step 1)
- [ ] Set Supabase Edge Function secrets (see Step 2)
- [ ] Commit and push changes to Git (see Step 4)
- [ ] Deploy to test environment (see Step 5)
- [ ] Verify checkout works with test Stripe card (see Step 6)

---

## Contact

Questions or issues?
- Open an issue in this repository
- Contact: info@sfdify.com

---

**Last Updated**: 2025-01-25
**Configuration Version**: Test Environment v2.0 (SFDIFY LLC Test Credentials)
