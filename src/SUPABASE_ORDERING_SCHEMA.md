# Supabase Ordering Schema (Testing Environment)

This document describes the persistent data model that now powers ordering, tracking, and courier orchestration for Shahirizada Fresh Market. All objects live inside the **testing** Supabase project (`cdfllxxtgguyveowmdis`), keeping production untouched while we integrate the UI.

## Key Concepts
- **Tenants** – isolates each white-label deployment (currently only `shahirizada`).
- **Customers & Addresses** – normalized identities tied to Supabase Auth users plus saved delivery addresses.
- **Menu Items** – canonical catalog rows so UI/menu JSON can sync into the database.
- **Orders / Items / Events** – captures every cart submission, the individual lines, and the timeline used by the tracker UI.
- **Courier Tasks** – stores DoorDash/Uber quotes, dispatch references, and tracking URLs.
- **Payment Intents** – placeholder records so we can attach processors later without backfilling.

## Tables & Relationships
| Table | Purpose | Important Columns / Notes |
| --- | --- | --- |
| `tenants` | Multi-tenant boundary, seeded with `shahirizada`. | `slug` unique, `config` JSON for overrides. |
| `customers` | Profile per `tenant_id` + `auth_user_id`. | `email` uses `citext`; one row per tenant/user. |
| `addresses` | Saved delivery addresses. | `latitude`/`longitude` decimals for courier distance checks. |
| `menu_items` | Database mirror of menu JSON. | `external_id` lets us sync from existing data. |
| `orders` | Core order header. | Enum fields: `fulfillment_type`, `status`, `payment_status`, `source`. Monetary columns stored as cents with correctness checks. |
| `order_items` | Line-level detail. | Supports fractional quantities (for per‑lb meats) and modifier JSON. |
| `order_events` | Timeline powering tracking UI. | Append-only, ordered by `created_at`. |
| `courier_tasks` | DoorDash/Uber orchestration. | Keeps quote + dispatch payloads, status, tracking URL. |
| `payment_intents` | Future processors. | Stores provider + status but currently flagged as `test`. |

## Indexes & Performance
- Time-series access: `(tenant_id, created_at desc)` on `orders`, plus status index for dashboard filters.
- Customer lookups: indexes on `customers.auth_user_id`, `orders.customer_id`, `addresses.customer_id`.
- Courier monitoring: `(provider, status)` index for queue workers.
- JSON-heavy tables (`menu_items`, `order_items`) stay lean while still exposing metadata for UI.

## Row Level Security
- Helper function `public.is_service_role()` gates privileged operations.
- Customers can only see/update their own rows (`auth.uid() = auth_user_id`).
- Orders, items, events, courier tasks, and payment intents are readable by the owning customer via joins; inserts/updates are restricted to owners or server-side Edge Functions (service role).
- Menu data is readable anonymously, write-protected.

## Usage Notes
1. **Testing only:** All changes target the testing Supabase project. If you need a fresh environment, branch from this project instead of production.
2. **Write Flow:** The UI (or an Edge Function) should:
   1. Ensure a `customers` row exists for the logged-in user (handled by the Edge Function).
   2. Insert/update `addresses` as needed.
   3. Insert `orders` + related `order_items`.
   4. Append `order_events` (`created`, `accepted`, etc.) to drive the tracker.
   5. Optionally create `courier_tasks` entries when calling DoorDash/Uber APIs.
3. **Totals:** `orders.total_cents` is enforced by a check constraint, preventing mismatched math when persisting carts.
4. **Future Payments:** When we wire up Stripe or DoorDash Drive payments, reuse `payment_intents` and keep `orders.payment_status` in sync.

## Edge Function APIs

The Supabase Edge Function (`/market-server`) now exposes REST endpoints that wrap the service-role logic so the client can stay on the public key:

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/orders` | Creates an order, items, timeline entry, and optional courier stub. Expects cart items, customer contact, fulfillment type, and totals (cents). |
| `GET` | `/orders/:id` | Returns a normalized order object with items, delivery address, totals, and timeline events. |
| `GET` | `/orders/track/:reference` | Looks up an order by UUID, order number, or the last digits of the order number (case-insensitive). |

Responses share a single shape so the UI (Cart confirmation, Status page, Track Order page) can hydrate from Supabase without touching service keys.

This schema is now authoritative for all business logic. Front-end atoms/hooks should call Edge Functions that read/write these tables, keeping UI code free of bespoke business logic.
