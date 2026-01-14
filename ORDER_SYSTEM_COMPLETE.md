# Complete Order System - Pickup & Delivery

## Overview

The system now correctly handles **both pickup AND delivery orders** with proper status progression and WhatsApp notifications.

## Order Flows

### 🛍️ Pickup Orders (25 minutes)

**Status Progression:**
```
1. created (immediately)         ← Customer places order
2. confirmed (immediately)       ← Auto-confirmed, no merchant action needed
3. preparing (after 2 minutes)   ← Auto-advanced by background job
4. ready (after 25 minutes total) ← Auto-advanced, WhatsApp sent
```

**Timeline:**
- `0:00` - Order placed & confirmed
- `2:00` - Status → preparing
- `25:00` - Status → ready (customer gets WhatsApp notification)

**Notifications:**
- ✅ Order confirmed (WhatsApp to customer & merchant)
- ✅ Order ready (WhatsApp to customer)

### 🚚 Delivery Orders (60+ minutes)

**Status Progression:**
```
1. created (immediately)          ← Customer places order
2. confirmed (when Uber accepts)  ← Via Uber webhook
3. preparing (courier→pickup)     ← Via Uber webhook: status="pickup"
4. ready (courier picks up)       ← Via Uber webhook: status="pickup_complete"
5. out_for_delivery (courier→customer) ← Via Uber webhook: status="dropoff"
6. delivered (completed)          ← Via Uber webhook: status="delivered"
```

**Timeline:**
- `0:00` - Order placed (status: created)
- `~5:00` - Uber confirms delivery (status: confirmed)
- `~10:00` - Courier en route to restaurant (status: preparing)
- `~20:00` - Courier picks up order (status: ready)
- `~25:00` - Courier en route to customer (status: out_for_delivery)
- `~60:00` - Order delivered (status: delivered)

**Notifications:**
- ✅ Order placed (WhatsApp to customer & merchant)
- ✅ Delivery confirmed (WhatsApp to customer & merchant)
- ✅ Courier en route to pickup (WhatsApp to customer & merchant)
- ✅ Order picked up (WhatsApp to customer & merchant)
- ✅ Out for delivery (WhatsApp to customer & merchant)
- ✅ Delivered (WhatsApp to customer & merchant)

## Architecture

### Backend Components

#### 1. **market-server** Edge Function
- Handles order creation
- Pickup orders: Start as "confirmed"
- Delivery orders: Start as "created", advance via Uber webhooks
- Sends initial WhatsApp notifications

#### 2. **pickup-status-updater** Edge Function (NEW)
- Runs every minute (scheduled)
- Auto-advances pickup order statuses based on elapsed time
- Sends WhatsApp when order is ready

#### 3. **Uber Webhooks**
- Receives delivery status updates from Uber
- Updates order status in database
- Sends WhatsApp to customer & merchant

### Frontend Components

#### 1. **StatusTracker** Component
- Shows different steps for pickup vs delivery
- Real-time updates via Supabase subscriptions
- Displays timestamps from order_events

#### 2. **Order Detail Pages**
- AccountOrderDetail.tsx
- Status.tsx
- TrackOrder.tsx

All pages subscribe to real-time order updates and automatically refresh when status changes.

## Database Schema

### Orders Table
```sql
fulfillment_type: 'pickup' | 'delivery'
status: 'created' | 'confirmed' | 'preparing' | 'ready' | 'out_for_delivery' | 'delivered'
pickup_eta: timestamp (for pickup orders)
delivery_eta: timestamp (for delivery orders)
```

### Order Events Table
```sql
order_id: uuid
status: varchar  -- matches order status
title: varchar   -- "Order Placed", "Preparing", "Ready", etc.
detail: text     -- Description
actor: varchar   -- 'customer', 'system', 'merchant'
created_at: timestamp
```

### Courier Tasks Table (delivery only)
```sql
order_id: uuid
delivery_id: varchar  -- Uber delivery ID
status: 'dispatching' | 'en_route' | 'completed' | 'cancelled'
tracking_url: varchar
raw_status: jsonb  -- Full Uber webhook data
```

## Deployment Steps

### 1. Deploy Edge Functions

```bash
# Deploy main server
npx supabase functions deploy market-server

# Deploy pickup status updater
npx supabase functions deploy pickup-status-updater
```

### 2. Set Environment Secrets

```bash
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

### 3. Configure Uber Webhook

In [Uber Direct Dashboard](https://direct.uber.com/developer):
- URL: `https://your-project.supabase.co/functions/v1/market-server/webhooks/uber`
- Events: `event.delivery_status`, `event.courier_update`, `event.refund`
- Copy signing key and set as secret

### 4. Schedule Pickup Status Updater

**Option A: Manual Cron (Recommended)**

Use GitHub Actions, Vercel Cron, or similar to call the function every minute:

```yaml
# .github/workflows/pickup-updater.yml
name: Pickup Status Updater
on:
  schedule:
    - cron: '* * * * *'  # Every minute
  workflow_dispatch:

jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - name: Trigger pickup updater
        run: |
          curl -X POST https://your-project.supabase.co/functions/v1/pickup-status-updater \
            -H "Authorization: Bearer ${{ secrets.SUPABASE_ANON_KEY }}"
```

**Option B: External Cron Service**

Use a service like:
- [cron-job.org](https://cron-job.org)
- [EasyCron](https://www.easycron.com)
- [UptimeRobot](https://uptimerobot.com)

Configure to call:
```
https://your-project.supabase.co/functions/v1/pickup-status-updater
```
Every minute.

**Option C: Supabase pg_cron (if available)**

```sql
-- Enable pg_cron extension
CREATE EXTENSION IF NOT EXISTS pg_cron;

-- Schedule the function
SELECT cron.schedule(
  'pickup-status-updater',
  '* * * * *',  -- Every minute
  $$
  SELECT net.http_post(
    url := 'https://your-project.supabase.co/functions/v1/pickup-status-updater',
    headers := '{"Authorization": "Bearer YOUR_ANON_KEY"}'::jsonb
  )
  $$
);
```

### 5. WhatsApp Opt-In

**Merchant:**
Send from +1 773 217 0707 to +18773677077:
```
join [your-twilio-sandbox-keyword]
```

**Customers:**
Each customer must send the same message before receiving WhatsApp.

## Testing

### Test Pickup Order

1. Place a pickup order
2. Check order status immediately: Should be "confirmed"
3. Wait 2 minutes, refresh: Should be "preparing"
4. Wait 25 minutes total, refresh: Should be "ready"
5. Customer should receive WhatsApp when ready

### Test Delivery Order

1. Place a delivery order
2. Check order status: Should be "created"
3. Wait for Uber to accept: Should change to "confirmed"
4. Monitor status as Uber sends webhooks
5. Both customer & merchant get WhatsApp at each step

### Monitor Logs

```bash
# Watch pickup updater
npx supabase functions logs pickup-status-updater --tail

# Watch main server
npx supabase functions logs market-server --tail
```

### Expected Logs (Pickup)

```
🔄 Running pickup status updater at 2025-01-15T12:00:00.000Z
📦 Found 1 pickup orders to check
📦 Updating order ABC123: confirmed → preparing (2min elapsed)
✅ Updated 1 pickup orders
```

### Expected Logs (Delivery via Webhook)

```
[Uber Webhook] Received event: event.delivery_status (delivery: del_xxx)
📦 Uber status "pickup" mapped to order status "preparing"
✅ Order status updated: confirmed → preparing
📲 Sending WhatsApp notification to customer
📲 Sending WhatsApp notification to merchant
```

## Troubleshooting

### Pickup Orders Not Advancing

**Problem:** Pickup order stuck at "confirmed"

**Solutions:**
1. Check pickup-status-updater is deployed:
   ```bash
   npx supabase functions list
   ```

2. Check it's being called every minute:
   - Check cron job logs
   - Manually trigger: `curl https://your-project.supabase.co/functions/v1/pickup-status-updater`

3. Check Edge Function logs:
   ```bash
   npx supabase functions logs pickup-status-updater --tail
   ```

### Delivery Orders Not Advancing

**Problem:** Delivery order stuck at "created" or "confirmed"

**Solutions:**
1. Verify Uber webhook is configured (see WHATSAPP_UBER_SETUP.md)
2. Check webhook signing key is correct
3. Check market-server logs for webhook events:
   ```bash
   npx supabase functions logs market-server | grep "Uber Webhook"
   ```

### WhatsApp Not Sending

**Problem:** No WhatsApp messages received

**Solutions:**
1. Verify Twilio secrets are set
2. Check recipient has opted in
3. Check Edge Function logs for Twilio errors

## Status Mapping Reference

### Pickup Status Mapping
| Database Status | Frontend Display | When |
|----------------|-----------------|------|
| `confirmed` | "Confirmed" | Immediately |
| `preparing` | "Preparing" | 2 minutes |
| `ready` | "Ready for Pickup" | 25 minutes |

### Delivery Status Mapping
| Uber Status | Database Status | Frontend Display | When |
|-------------|----------------|-----------------|------|
| `pending` | `confirmed` | "Confirmed" | Uber accepts |
| `pickup` | `preparing` | "Preparing" | Courier→pickup |
| `pickup_complete` | `ready` | "Ready" | Picked up |
| `dropoff` | `out_for_delivery` | "Out for Delivery" | Courier→customer |
| `delivered` | `delivered` | "Delivered" | Completed |

## Real-Time Updates

The frontend automatically receives updates via Supabase real-time subscriptions:

```typescript
// Subscriptions active on order detail pages:
- orders table (status changes)
- order_events table (new events)
- courier_tasks table (delivery updates)
```

No polling needed - updates appear instantly when status changes!

## File Reference

### Backend
- [market-server/index.ts](supabase/functions/market-server/index.ts) - Order creation
- [market-server/uber-webhooks.ts](supabase/functions/market-server/uber-webhooks.ts) - Delivery webhooks
- [market-server/twilio.ts](supabase/functions/market-server/twilio.ts) - WhatsApp notifications
- [pickup-status-updater/index.ts](supabase/functions/pickup-status-updater/index.ts) - Pickup auto-advancement

### Frontend
- [src/components/status/StatusTracker.tsx](src/components/status/StatusTracker.tsx) - Status display
- [src/pages/AccountOrderDetail.tsx](src/pages/AccountOrderDetail.tsx) - Order details with real-time
- [src/pages/Status.tsx](src/pages/Status.tsx) - Order status page
- [src/pages/TrackOrder.tsx](src/pages/TrackOrder.tsx) - Public tracking

## Summary

✅ Pickup orders: 25-minute timeline, fully automated
✅ Delivery orders: Uber-driven, real-time webhooks
✅ WhatsApp-only notifications (no SMS)
✅ Merchant notifications for ALL status changes
✅ Real-time frontend updates
✅ Complete status tracking
✅ Comprehensive logging for debugging
