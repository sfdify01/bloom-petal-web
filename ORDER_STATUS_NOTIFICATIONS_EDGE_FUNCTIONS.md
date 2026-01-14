# Order Status Notifications + Live Activity Guide (Supabase Edge Functions)

This guide explains how to send order status push notifications from Supabase Edge Functions and how those pushes drive Live Activities (iOS lock screen + Dynamic Island) and Android live activity notifications in the Flutter app.

## Overview

High-level flow:

1. Flutter app registers with OneSignal and logs in with External ID (Supabase user ID).
2. Flutter app writes a record to `public.push_tokens` (for audit/fallback).
3. Edge function updates order status in the database.
4. Edge function calls OneSignal REST API with a payload that includes order data.
5. Flutter app receives the push and updates the Live Activity UI on-device.

Live Activities are updated on-device, not directly by the server. The server sends the push with order data, and the app updates the Live Activity UI.

## Required Secrets (Supabase Edge Functions)

Add these secrets in both test and production projects (see `SUPABASE_SECRETS_SETUP.md` for how to set them):

- `ONESIGNAL_APP_ID`
- `ONESIGNAL_REST_API_KEY`
- `ONESIGNAL_ANDROID_CHANNEL_ID` (optional, if you use custom Android channels)

If you query `public.push_tokens` inside edge functions:

- `SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY`

## Expected Push Payload (Contract)

The Flutter app listens for order updates with these keys in the push `data` object.

Required:
- `orderId` (string)
- `status` (string: `confirmed`, `preparing`, `out_for_delivery`, `ready`, `delivered`, `canceled`)

Recommended (optional):
- `orderNumber` (string)
- `progress` (number 0.0-1.0)
- `fulfillmentType` (string: `delivery` or `pickup`)
- `etaMinutes` (number)
- `title` (string)
- `subtitle` (string)
- `icon` (string; asset name or URL)
- `deeplink` (string; app route like `shahirizada://orders/<id>`)

If `progress` is not provided, the app will use a fallback based on `status`.

## Database Table: `public.push_tokens`

The Flutter app stores push metadata here so Edge Functions can use it as a fallback.

Expected columns:
- `id` uuid
- `user_id` uuid
- `onesignal_player_id` text
- `platform` text
- `device_id` text
- `is_active` boolean
- `created_at` timestamptz
- `updated_at` timestamptz

RLS should allow the user to upsert their own token and deny cross-user access.

## Edge Function Helper (OneSignal)

Add a helper to `supabase/functions/market-server` (for example `notifications.ts`) and call it from any route that changes order status.

```ts
// supabase/functions/market-server/notifications.ts
import { createClient } from "https://esm.sh/@supabase/supabase-js@2";

type OrderPushPayload = {
  userId: string;
  orderId: string;
  orderNumber?: string;
  status: string;
  progress?: number;
  fulfillmentType?: "delivery" | "pickup";
  etaMinutes?: number;
};

const ONESIGNAL_APP_ID = Deno.env.get("ONESIGNAL_APP_ID");
const ONESIGNAL_REST_API_KEY = Deno.env.get("ONESIGNAL_REST_API_KEY");
const ONESIGNAL_ANDROID_CHANNEL_ID = Deno.env.get("ONESIGNAL_ANDROID_CHANNEL_ID");

const SUPABASE_URL = Deno.env.get("SUPABASE_URL");
const SUPABASE_SERVICE_ROLE_KEY = Deno.env.get("SUPABASE_SERVICE_ROLE_KEY");

const supabase = SUPABASE_URL && SUPABASE_SERVICE_ROLE_KEY
  ? createClient(SUPABASE_URL, SUPABASE_SERVICE_ROLE_KEY)
  : null;

const statusLabel = (status: string) => {
  switch (status) {
    case "confirmed":
      return "Confirmed";
    case "preparing":
      return "Preparing";
    case "out_for_delivery":
      return "Out for delivery";
    case "ready":
      return "Ready for pickup";
    case "delivered":
      return "Delivered";
    case "canceled":
      return "Canceled";
    default:
      return "Updated";
  }
};

const fallbackProgress = (status: string) => {
  switch (status) {
    case "confirmed":
      return 0.2;
    case "preparing":
      return 0.5;
    case "out_for_delivery":
      return 0.8;
    case "ready":
      return 0.8;
    case "delivered":
      return 1.0;
    case "canceled":
      return 1.0;
    default:
      return 0.1;
  }
};

const getPlayerIds = async (userId: string) => {
  if (!supabase) return [] as string[];
  const { data } = await supabase
    .from("push_tokens")
    .select("onesignal_player_id")
    .eq("user_id", userId)
    .eq("is_active", true);
  return (data ?? [])
    .map((row) => row.onesignal_player_id)
    .filter((id): id is string => Boolean(id));
};

export const sendOrderStatusPush = async (payload: OrderPushPayload) => {
  if (!ONESIGNAL_APP_ID || !ONESIGNAL_REST_API_KEY) {
    throw new Error("Missing OneSignal secrets");
  }

  const progress = typeof payload.progress === "number"
    ? payload.progress
    : fallbackProgress(payload.status);

  const data = {
    orderId: payload.orderId,
    orderNumber: payload.orderNumber,
    status: payload.status,
    progress,
    fulfillmentType: payload.fulfillmentType,
    etaMinutes: payload.etaMinutes,
    title: "Order update",
    subtitle: payload.orderNumber
      ? `Order #${payload.orderNumber}`
      : "Order update",
    deeplink: `shahirizada://orders/${payload.orderId}`,
  };

  const includeExternalUserIds = [payload.userId];
  const includePlayerIds = await getPlayerIds(payload.userId);

  const body: Record<string, unknown> = {
    app_id: ONESIGNAL_APP_ID,
    target_channel: "push",
    headings: { en: "Order update" },
    contents: { en: `Order ${statusLabel(payload.status)}` },
    data,
    ios_badgeType: "Increase",
    ios_badgeCount: 1,
  };

  if (ONESIGNAL_ANDROID_CHANNEL_ID) {
    body.android_channel_id = ONESIGNAL_ANDROID_CHANNEL_ID;
  }

  // Prefer External IDs, fallback to player IDs if needed.
  if (includeExternalUserIds.length) {
    body.include_external_user_ids = includeExternalUserIds;
    body.channel_for_external_user_ids = "push";
  } else if (includePlayerIds.length) {
    body.include_player_ids = includePlayerIds;
  }

  const response = await fetch("https://api.onesignal.com/notifications", {
    method: "POST",
    headers: {
      "Content-Type": "application/json; charset=utf-8",
      Authorization: `Key ${ONESIGNAL_REST_API_KEY}`,
    },
    body: JSON.stringify(body),
  });

  if (!response.ok) {
    const text = await response.text();
    throw new Error(`OneSignal error: ${response.status} ${text}`);
  }
};
```

## Where to Call It

Call `sendOrderStatusPush` anywhere you update an order status in edge functions.

Typical candidates:
- `supabase/functions/market-server/index.ts` order status handlers
- `supabase/functions/pickup-status-updater` when pickup status changes
- Any webhook handler that changes `orders.status`

Example usage:

```ts
import { sendOrderStatusPush } from "./notifications.ts";

await sendOrderStatusPush({
  userId: order.user_id,
  orderId: order.id,
  orderNumber: order.order_number,
  status: order.status,
  fulfillmentType: order.fulfillment_type,
  etaMinutes: order.eta_minutes,
});
```

## Live Activity Behavior

The Flutter app updates Live Activities using the push `data` keys above. Make sure your push includes:
- `orderId`
- `status`

The app will:
- Start or update the Live Activity for the order
- Update the progress bar and status text
- End the Live Activity when status is `delivered` or `canceled`

## Testing

1. Confirm the mobile app is logged into OneSignal with External ID (Supabase user ID).
2. Update an order status through the edge function.
3. Verify in OneSignal dashboard -> Delivery -> Sent Messages.
4. Verify Live Activity updates on iOS (lock screen + Dynamic Island) and Android live activity notification.

Example OneSignal test via curl:

```bash
curl -X POST https://api.onesignal.com/notifications \
  -H "Content-Type: application/json; charset=utf-8" \
  -H "Authorization: Key YOUR_ONESIGNAL_REST_API_KEY" \
  -d '{
    "app_id": "YOUR_ONESIGNAL_APP_ID",
    "target_channel": "push",
    "include_external_user_ids": ["USER_ID"],
    "channel_for_external_user_ids": "push",
    "headings": {"en": "Order update"},
    "contents": {"en": "Order preparing"},
    "data": {
      "orderId": "ORDER_ID",
      "orderNumber": "1234",
      "status": "preparing",
      "progress": 0.5,
      "fulfillmentType": "delivery",
      "etaMinutes": 20,
      "deeplink": "shahirizada://orders/ORDER_ID"
    }
  }'
```

## Troubleshooting

- No push received: verify `ONESIGNAL_APP_ID` and `ONESIGNAL_REST_API_KEY` are set for the project and function was redeployed.
- External ID not found: ensure the app calls `OneSignal.login(userId)` after Supabase auth is established.
- Live Activity not updating: ensure the push includes `data.orderId` and `data.status` and the device is iOS 16.1+.
- Android notification not updating: ensure the app is not force-closed and notification permission is granted.

## Environment Summary

| Environment | Supabase Project | Edge Function URL |
| --- | --- | --- |
| Test | `pbzpqsdjaiynrpjpubai` | `https://pbzpqsdjaiynrpjpubai.supabase.co/functions/v1/market-server` |
| Production | `cdfllxxtgguyveowmdis` | `https://cdfllxxtgguyveowmdis.supabase.co/functions/v1/market-server` |
