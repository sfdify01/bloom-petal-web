# 🔧 Admin Login Fix - Complete Solution

## 📊 What the Diagnostic Showed

✅ **Health Check:** Working  
❌ **Login Endpoint:** "Failed to fetch"

## 🎯 Root Cause

**CORS Configuration Issue**

The Edge Function doesn't allow credentials (cookies) in cross-origin requests. The login endpoint uses `credentials: 'include'` to set session cookies, but the CORS configuration blocks this.

## ✅ The Fix

I've updated `/supabase/functions/market-server/index.tsx` with proper CORS configuration:

```typescript
cors({
  origin: (origin) => origin || "*",
  credentials: true, // ← This is the key fix!
  allowHeaders: ["Content-Type", "Authorization", "Cookie"],
  allowMethods: ["GET", "POST", "PUT", "DELETE", "OPTIONS"],
  exposeHeaders: ["Content-Length", "Set-Cookie"],
  maxAge: 600,
})
```

---

## 🚀 **ACTION REQUIRED: Redeploy the Edge Function**

The code is fixed, but you need to **redeploy** the Edge Function for it to take effect.

### Method 1: Supabase CLI (Recommended)

```bash
# Install if you haven't already
npm install -g supabase

# Login
supabase login

# Link to your project
supabase link --project-ref cdfllxxtgguyveowmdis

# Deploy the updated function
supabase functions deploy server
```

### Method 2: Supabase Dashboard

1. Go to: https://supabase.com/dashboard/project/cdfllxxtgguyveowmdis/functions
2. Find the `server` function
3. Click **Edit**
4. Copy the entire contents of `/supabase/functions/market-server/index.tsx`
5. Paste and **Deploy**

---

## 🧪 After Redeploying

### 1. Test Again

Visit `/test-admin` and click "Run Connection Test"

**Expected results:**
- ✅ Health Check: Status 200
- ✅ Login Endpoint: Status 401 (wrong password, but endpoint works!)
- ✅ Login (Without Credentials): Status 401

### 2. Login

Go to `/admin` and enter password: `changeme`

It should work now! 🎉

---

## 🔐 Optional: Change the Password

After first login, you should change the password:

```bash
# Using Supabase CLI
supabase secrets set ADMIN_PASSWORD=your-secure-password-here

# Or in the dashboard
# Go to: Edge Functions > server > Settings > Secrets
# Add: ADMIN_PASSWORD = your-secure-password-here
```

---

## 📝 Summary

1. **Problem:** CORS blocks cookies/credentials
2. **Fix:** Updated CORS config to allow credentials
3. **Action:** Redeploy the Edge Function
4. **Test:** Visit `/test-admin`
5. **Login:** Password is `changeme`

That's it! Once you redeploy, the admin will work perfectly.
