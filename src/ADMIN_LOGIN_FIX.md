# Admin Login "Failed to Fetch" - SOLUTION

## 🔴 The Problem

You're seeing "Failed to fetch" error when trying to login at `/admin`.

**This is NOT a password error** - it's a network error. The server isn't responding.

---

## ✅ The Solution

### Step 1: Test the Connection

Navigate to:
```
/test-admin
```

This will run diagnostic tests and tell you exactly what's wrong.

---

## 🎯 Most Likely Cause

**The Supabase Edge Function is not deployed.**

The admin system requires a backend server (Edge Function) to be running on Supabase. The code exists in your project at `/supabase/functions/market-server/index.tsx`, but it needs to be **deployed** to Supabase.

---

## 🚀 How to Deploy the Edge Function

### Option 1: Using Supabase CLI (Recommended)

```bash
# 1. Install Supabase CLI
npm install -g supabase

# 2. Login to Supabase
supabase login

# 3. Link to your project
supabase link --project-ref cdfllxxtgguyveowmdis

# 4. Deploy the server function
supabase functions deploy server

# 5. Set the admin password (optional, default is 'changeme')
supabase secrets set ADMIN_PASSWORD=your-secure-password
```

### Option 2: Using Supabase Dashboard

1. Go to https://supabase.com/dashboard/project/cdfllxxtgguyveowmdis
2. Click **Edge Functions** in the sidebar
3. Click **Create a new function**
4. Name it: `server`
5. Copy ALL the code from `/supabase/functions/market-server/index.tsx`
6. Paste it into the function editor
7. Click **Deploy**
8. (Optional) Set environment variable `ADMIN_PASSWORD` in Function Settings

---

## 🧪 Verify It's Working

After deploying, test this URL in your browser:

```
https://cdfllxxtgguyveowmdis.supabase.co/functions/v1/market-server/health
```

**Expected response:**
```json
{"status":"ok"}
```

If you see that, you're good to go! ✅

---

## 🔐 Then Try Login Again

1. Go to `/admin`
2. Enter password: `changeme` (or your custom password if you set one)
3. You should now be logged in!

---

## 🔧 Alternative: Check Current Deployment

Go to your Supabase dashboard and check if any Edge Functions are already deployed:

https://supabase.com/dashboard/project/cdfllxxtgguyveowmdis/functions

If you see a function there, check its logs to see if there are any errors.

---

## 📞 Still Not Working?

Run the diagnostic tool at `/test-admin` and it will tell you:

- ✅ If the server is accessible
- ❌ What the exact error is
- 📋 Detailed connection information

---

## Quick Summary

1. **Problem:** "Failed to fetch" = Server not responding
2. **Cause:** Edge Function not deployed
3. **Solution:** Deploy it using Supabase CLI or Dashboard
4. **Test:** Visit `/test-admin` to diagnose
5. **Verify:** Check health endpoint returns `{"status":"ok"}`
6. **Login:** Use password `changeme` at `/admin`

That's it! The admin will work once the Edge Function is deployed.
