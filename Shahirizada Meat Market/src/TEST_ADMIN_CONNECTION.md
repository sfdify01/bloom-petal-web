# Test Admin Connection

## ⚠️ "Failed to fetch" Error

This error means the Supabase Edge Function server is not responding.

---

## Quick Diagnosis

### 1. Check Browser Console

Open your browser's Developer Tools (F12) and look at the Console tab.

You should see error details including:
- The API URL being called
- The exact error message
- Network request details

---

## Expected API URL

Your admin login should be calling:
```
https://cdfllxxtgguyveowmdis.supabase.co/functions/v1/make-server-a05c3297/admin/login
```

---

## Test the Server Directly

### Test 1: Health Check

Open this URL in your browser:
```
https://cdfllxxtgguyveowmdis.supabase.co/functions/v1/make-server-a05c3297/health
```

**Expected Response:**
```json
{"status":"ok"}
```

**If you get an error:** The Edge Function is not deployed or not running.

---

## Solution: Deploy the Edge Function

The Edge Function code is in `/supabase/functions/server/index.tsx` but it needs to be deployed to Supabase.

### Option 1: Supabase CLI (Recommended)

```bash
# Install Supabase CLI
npm install -g supabase

# Login to Supabase
supabase login

# Link to your project
supabase link --project-ref cdfllxxtgguyveowmdis

# Deploy the function
supabase functions deploy server
```

### Option 2: Supabase Dashboard

1. Go to https://supabase.com/dashboard/project/cdfllxxtgguyveowmdis
2. Navigate to **Edge Functions**
3. Create a new function named `server`
4. Copy the contents of `/supabase/functions/server/index.tsx`
5. Paste and deploy

---

## Temporary Workaround: Local Development

If you can't deploy right now, you can test locally:

```bash
# Start Supabase locally
supabase start

# Serve the function locally
supabase functions serve server
```

Then update `/lib/admin/api-client.ts` temporarily:

```typescript
const BASE_URL = `http://localhost:54321/functions/v1/make-server-a05c3297`;
```

---

## Alternative: Check if Function Exists

Go to your Supabase dashboard:
https://supabase.com/dashboard/project/cdfllxxtgguyveowmdis/functions

Look for a function named **"server"** or **"make-server-a05c3297"**

- ✅ If it exists: Check if it's deployed and running
- ❌ If it doesn't exist: You need to deploy it (see above)

---

## After Deploying

1. Test the health endpoint again
2. Try logging in with password: `changeme`
3. If still issues, check the Edge Function logs in Supabase dashboard

---

## Quick Summary

**Problem:** "Failed to fetch" error  
**Cause:** Supabase Edge Function not deployed  
**Solution:** Deploy the function using Supabase CLI or Dashboard  
**Test URL:** https://cdfllxxtgguyveowmdis.supabase.co/functions/v1/make-server-a05c3297/health  
**Expected:** `{"status":"ok"}`  

Once deployed, login will work with password `changeme`.
