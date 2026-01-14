# Comprehensive Cart & Stripe Connect Implementation Summary

**Scope:** Cart experience audit, Jotai state tightening, Supabase configuration, and production Stripe Connect payment integration for Shahirizada Fresh Market.

## Key Outcomes
1. **Pricing + Cart Reliability** – Fixed rounding/fee bugs, centralized math inside cart atoms, and provided derived totals for UI parity.
2. **Jotai Architecture** – Cart, checkout, and configuration atoms now enforce the "business logic lives in atoms" rule; complex selectors (totals, taxes, delivery fees) are memoized and testable.
3. **Stripe Connect Payments** – Real PaymentIntent lifecycle via Supabase Edge Functions, client-side Payment Element UI, and automatic fee handling/application-fee routing to the connected account (`acct_1SRs0KELeuKYRuTW`).
4. **Uber Direct Delivery** – Live quote endpoint plus automated delivery creation post-checkout (with courier_tasks persistence + tracking metadata in orders).
5. **Ordering Schema** – New Supabase migration seeds tenants, customers, addresses, menu_items, orders, order_items, order_events, courier_tasks, and payment_intents with service-role RLS policies.

---

## 1. Cart & Pricing Fixes
- Normalized cents across all atoms and components (no more mixing floats + cents).
- Added discount, service fee, delivery fee helpers so totals remain in sync with backend validation (constraint `orders_total_math`).
- `SmartCart` → `CheckoutStepDetails` share a consistent `totals` contract so PaymentIntent amount always equals `total_cents`.

### Relevant Atoms
```
cartTotalsAtom          // subtotal, tax, tip, service fee, delivery logic
orderSubmissionStatus   // UI feedback for checkout flow
placeOrderAtom          // marshals payload + calls Supabase edge function
```

---

## 2. Stripe Connect Integration
### Edge Function (`supabase/functions/market-server/index.tsx`)
- `POST /payments/intent`
  - Validates amount + tenant config.
  - Calls `createConnectPaymentIntent` (Deno helper around `npm:stripe` v2024-06-20) with `transfer_data.destination` and optional application fee (platform fee falls back to tenant BPS if service fee is zero).
  - Persists intent to `payment_intents` table for auditing.
- `POST /orders`
  - Requires `paymentIntentId` when `payment_method === 'card'`.
  - Retrieves PaymentIntent from Stripe, checks ownership + amount, then marks `orders.payment_status` = `paid | processing`.
  - Links record via `payment_intent_id` FK and mirrors metadata.

### Client (`CheckoutStepDetails.tsx`)
- Uses `@stripe/react-stripe-js` Payment Element with publishable key sourced from config (`config.stripe.publishableKey` fallback to `VITE_STRIPE_PUBLISHABLE_KEY`).
- Creates/refreshes PaymentIntent whenever totals change (subtotal, service fee, tip, delivery, tax, discount) and stores the ID in `CheckoutFormData` so `placeOrderAtom` always sends it.
- Confirms payment with `stripe.confirmPayment({ redirect: 'if_required' })`, then forwards `paymentIntentId` to Supabase.
- Button disabled while intent is initializing or if card flow lacks an intent ID.

### Config Updates
```
stripe: {
  publishableKey: 'pk_test_51Rya7iCdngFoejRNbN0Qlu5RFwfziY2drYVliPw6BfFSd0SL6QMuXQiwr9GCHh7KsG1EPyc19j3vKyJfsZcLnQN900TuCOZhcz',
  connectAccountId: 'acct_1SRs0KELeuKYRuTW',
  applicationFeePercent: 1
}
```
`stripePublishableKeyAtom` replaces the legacy POS-specific atoms so UI code can quickly read the publishable key.

---

## 3. Uber Direct Dispatch
- `POST /market-server/delivery/quote` proxies live Uber Direct quotes using cached OAuth tokens. Requires `UBER_DIRECT_CUSTOMER_ID`, `UBER_DIRECT_CLIENT_ID`, and `UBER_DIRECT_CLIENT_SECRET` env vars (optional overrides for auth/api URLs).
- `/orders` now enforces a fresh quote for delivery carts, creates the Uber delivery immediately after payment succeeds, and persists courier metadata (`courier_tasks` + order metadata with tracking URL / delivery id).
- Frontend checkout auto-fetches quotes as soon as a valid delivery address is entered, surfaces status messaging, and blocks submission while the quote is pending.
- Migration `20250126_add_tenant_config_and_uber.sql` seeds pickup address/phone metadata and adds `courier_tasks.delivery_id`.

---

## 4. Supabase Schema (Migration `20250124_ordering_and_payments.sql`)
Highlights:
- `tenants` now track `stripe_connect_account_id` + `stripe_application_fee_bps`.
- `payment_intents` table: amount, currency, status, application fee, metadata, tenant FK.
- `orders.payment_intent_id` FK + math constraints to guard backend totals.
- RLS enabled everywhere with `public.is_service_role()` gating writes; menu items expose a public SELECT policy so storefront can hydrate without secrets.

Tables created or updated: `tenants`, `customers`, `addresses`, `menu_items`, `payment_intents`, `orders`, `order_items`, `order_events`, `courier_tasks`.

---

## 5. Next Steps / Go-Live Checklist
1. **Environment Variables**
   - `STRIPE_SECRET_KEY` (test key already provided)
   - `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` (Edge Function uses them today).
2. **Stripe Dashboard**
   - Enable dynamic payment methods or keep card-only for launch.
   - Confirm `acct_1SRs0KELeuKYRuTW` has payouts/banking configured in test mode.
3. **Webhook (Future)**
   - Add `/payments/webhook` handler to reconcile `payment_intent.succeeded`/`payment_intent.payment_failed` and reflect in `orders.payment_status`.
4. **Admin UI**
   - Expose payment intent list + status to help operators reconcile payouts vs. service fees.

With these changes, the cart flow now mirrors production Stripe Connect behavior: totals stay consistent from UI → Supabase → Stripe, customers are created automatically during checkout, and funds route to the connected account with room for platform fees. This lays the foundation for finishing the Shahirizada showcase app and, later, templating the Tabsy platform.
