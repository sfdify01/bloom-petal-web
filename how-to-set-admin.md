# How to Set Admin Access (Supabase)

This project uses Supabase roles to gate the `/admin` dashboard. Only users with the `admin` role in their Supabase user metadata can access admin pages and APIs.

## 1) Set admin role in Supabase Dashboard
1. Open Supabase → **Authentication → Users**.
2. Select the user (or create one).
3. Edit **App Metadata** and set:
   ```json
   {
     "roles": ["admin"]
   }
   ```
4. Save. (You can also use `role` instead of `roles`—the code normalizes both.)

## 2) Sign in
- Use the normal login flow (email/password or OTP).  
- After sign-in, the `/admin` page checks your JWT for `admin` role and grants access.

## 3) Programmatic role assignment (Supabase Admin API)
```ts
import { createClient } from '@supabase/supabase-js';

const supabase = createClient(SUPABASE_URL, SUPABASE_SERVICE_ROLE_KEY);

await supabase.auth.admin.updateUserById('<USER_ID>', {
  app_metadata: { roles: ['admin'] },
});
```

## 4) Verifying access
- Visit `/admin`. If you see “Admin access required,” the signed-in user is missing the `admin` role.
- Ensure you are signed in with the correct account and that `app_metadata.roles` includes `admin`.

## 5) Notes & security
- Admin APIs also require an `admin` role in the Supabase JWT.
- Remove admin access by clearing the role:
  ```json
  { "roles": [] }
  ```
- Keep service-role keys secret; use the dashboard for manual role changes and the Admin API only from secure environments.
