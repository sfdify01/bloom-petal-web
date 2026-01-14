# 🔐 Configuration Guide

## Overview

All API credentials and configuration for the Tabsy Restaurant Template are managed in a single file: `/lib/config.ts`

This makes it easy to:
- ✅ Update credentials in one place
- ✅ Switch between test and production keys
- ✅ Version control configuration (excluding secrets)
- ✅ Deploy to different environments

---

## Configuration File

Location: `/lib/config.ts`

```typescript
export const config = {
  // Stripe Payment
  stripe: {
    publishableKey: 'pk_test_demo', // Your Stripe publishable key
  },

  // Toast POS
  toast: {
    apiUrl: 'https://api.toasttab.com/orders/v2',
    apiKey: '',        // Add your Toast API key
    restaurantId: '',  // Add your Toast restaurant ID
  },

  // Square POS
  square: {
    apiUrl: 'https://connect.squareup.com/v2',
    accessToken: '',   // Add your Square access token
  },

  // DoorDash Drive
  doordash: {
    apiUrl: 'https://openapi.doordash.com/drive/v2',
    developerId: '',     // Add your DoorDash developer ID
    keyId: '',           // Add your DoorDash key ID
    signingSecret: '',   // Add your DoorDash signing secret
  },

  // Uber Direct
  uber: {
    apiUrl: 'https://api.uber.com/v1/customers',
    customerId: '',      // Add your Uber customer ID
    clientId: '',        // Add your Uber client ID
    clientSecret: '',    // Add your Uber client secret
  },
};
```

---

## Quick Setup

### 1. Development (Testing)

Use test/demo credentials:

```typescript
// /lib/config.ts
export const config = {
  stripe: {
    publishableKey: 'pk_test_51234567890abcdef', // Stripe test key
  },
  toast: {
    apiKey: 'YOUR_TOAST_TEST_KEY',
    restaurantId: 'YOUR_TEST_RESTAURANT_ID',
  },
  // ... other test credentials
};
```

### 2. Production

Replace with live credentials:

```typescript
export const config = {
  stripe: {
    publishableKey: 'pk_live_51234567890abcdef', // Stripe LIVE key
  },
  toast: {
    apiKey: 'YOUR_TOAST_LIVE_KEY',
    restaurantId: 'YOUR_LIVE_RESTAURANT_ID',
  },
  // ... other live credentials
};
```

---

## Service-Specific Setup

### Stripe

1. Sign up at [stripe.com](https://stripe.com)
2. Get your publishable key from Dashboard → Developers → API keys
3. Use `pk_test_...` for testing
4. Use `pk_live_...` for production

```typescript
stripe: {
  publishableKey: 'pk_test_51H...', // or pk_live_51H...
}
```

### Toast POS

1. Sign up for Toast POS API access
2. Get credentials from Toast Developer Portal
3. Configure restaurant ID

```typescript
toast: {
  apiUrl: 'https://api.toasttab.com/orders/v2',
  apiKey: 'your-api-key',
  restaurantId: 'your-restaurant-guid',
}
```

### Square

1. Create app in [Square Developer Dashboard](https://developer.squareup.com/)
2. Generate access token
3. Use sandbox token for testing

```typescript
square: {
  apiUrl: 'https://connect.squareup.com/v2',
  accessToken: 'EAAAl...',
}
```

### Stripe Connect (linked account)

1. Enable Connect in the Stripe Dashboard and keep test mode active.
2. Create or connect the restaurant's Standard account (e.g., `acct_1SRs0KELeuKYRuTW`).
3. Store the publishable key + connected account id in `/lib/config.ts` and the secret key in Supabase Edge Function env vars.

```typescript
stripe: {
  publishableKey: 'pk_test_51Rya7i...',
  connectAccountId: 'acct_1SRs0KELeuKYRuTW',
  applicationFeePercent: 1,
}
```

### Uber Direct (Server-side Only)

Uber courier dispatch is handled inside the Supabase Edge Function. Set the following environment variables on the Supabase project / Edge Function runtime (never expose them to the client):

```
UBER_DIRECT_CUSTOMER_ID=4a48c1e1-19b6-59a6-8e08-13c63435b98e
UBER_DIRECT_CLIENT_ID=FU2pZGrRaGBRv11sYHkvVPmeMs8wF8Fw
UBER_DIRECT_CLIENT_SECRET=7lV-6DzXM83Q28W6np0PrFY5-8SMiBPs6eE9tSV4
# Optional overrides
UBER_DIRECT_API_URL=https://api.uber.com/v1
UBER_DIRECT_AUTH_URL=https://auth.uber.com/oauth/v2/token
```

The storefront automatically requests live quotes and dispatches after checkout when these variables are present.

### DoorDash Drive

1. Apply for DoorDash Drive access
2. Get developer credentials
3. Configure signing secret

```typescript
doordash: {
  apiUrl: 'https://openapi.doordash.com/drive/v2',
  developerId: 'your-developer-id',
  keyId: 'your-key-id',
  signingSecret: 'your-signing-secret',
}
```

### Uber Direct

1. Sign up for Uber Direct
2. Get customer ID and OAuth credentials
3. Configure client ID and secret

```typescript
uber: {
  apiUrl: 'https://api.uber.com/v1/customers',
  customerId: 'your-customer-id',
  clientId: 'your-client-id',
  clientSecret: 'your-client-secret',
}
```

---

## Security Best Practices

### ⚠️ Important

**Never commit real credentials to Git!**

### Option 1: Environment-Specific Files

Create separate config files:

```
/lib/config.ts           - Default/development
/lib/config.production.ts - Production (gitignored)
```

```typescript
// /lib/config.ts
let config = { /* development config */ };

if (import.meta.env.PROD) {
  config = await import('./config.production');
}

export { config };
```

### Option 2: .gitignore Credentials

Add to `.gitignore`:
```
/lib/config.ts
```

Keep a template:
```
/lib/config.template.ts  # Committed
/lib/config.ts           # Gitignored, actual credentials
```

### Option 3: Backend API

Load config from secure backend:

```typescript
// /lib/config.ts
export async function loadConfig() {
  const response = await fetch('/api/config', {
    headers: {
      'Authorization': `Bearer ${sessionToken}`
    }
  });
  return await response.json();
}

// Usage
const config = await loadConfig();
```

---

## Checking Configuration

Use the helper function to check if services are configured:

```typescript
import { isConfigured } from './lib/config';

if (isConfigured('stripe')) {
  // Stripe is ready
  initializeStripePayments();
}

if (isConfigured('toast')) {
  // Toast POS is configured
  enablePOSIntegration();
}
```

---

## Testing Without Real Credentials

The app works in **demo mode** with empty credentials:

1. **Mock API responses** - All adapters return mock data if API calls fail
2. **Local testing** - Orders work with mock POS/courier data
3. **No external calls** - Safe to test without real accounts

Example:
```typescript
// Toast adapter with empty API key
toast: {
  apiKey: '', // Empty
}

// Still works! Returns mock order ID
const result = await createOrder(orderInput);
// Returns: { pos_order_id: 'TOAST-1234567890' }
```

---

## Deployment Checklist

Before deploying to production:

- [ ] Add real Stripe publishable key
- [ ] Add POS credentials (Toast/Square) + Stripe keys
- [ ] Add courier credentials (DoorDash/Uber)
- [ ] Test with real API calls
- [ ] Verify webhook endpoints
- [ ] Enable HTTPS
- [ ] Set up error logging (Sentry, etc.)
- [ ] Monitor API usage and limits

---

## Troubleshooting

### "API Key Invalid" Error

1. Check credentials in `/lib/config.ts`
2. Verify API key format (test vs live)
3. Check account status and permissions

### "Configuration Not Found" Error

1. Ensure `/lib/config.ts` exists
2. Check import paths in adapter files
3. Rebuild the app

### Services Not Working

1. Use `isConfigured()` to check setup
2. Check browser console for API errors
3. Verify webhook endpoints are accessible
4. Test with mock mode first

---

## Example: Multi-Tenant Configuration

For multiple restaurants:

```typescript
// /lib/config.ts
const configs = {
  demo: {
    stripe: { publishableKey: 'pk_test_demo' },
    toast: { apiKey: 'demo-key' },
  },
  restaurant1: {
    stripe: { publishableKey: 'pk_live_rest1' },
    toast: { apiKey: 'rest1-key' },
  },
  restaurant2: {
    stripe: { publishableKey: 'pk_live_rest2' },
    square: { accessToken: 'rest2-token' },
  },
};

export function getConfig(tenant: string) {
  return configs[tenant] || configs.demo;
}
```

---

## Need Help?

- Stripe: https://stripe.com/docs
- Toast: https://doc.toasttab.com/
- Square: https://developer.squareup.com/
- Stripe Connect: https://docs.stripe.com/connect
- DoorDash: https://developer.doordash.com/
- Uber: https://developer.uber.com/

---

**Next Steps:** Once configured, test the ordering flow end-to-end!
