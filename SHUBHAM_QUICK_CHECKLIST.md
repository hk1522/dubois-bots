# ✅ QUICK CHECKLIST: Get "Advertisement with Shubham" Live

## PHASE 1: Get Credentials from Meta (1-2 hours)
- [ ] Go to https://developers.facebook.com
- [ ] Create account & verify email
- [ ] Create a new App
- [ ] Add WhatsApp product to app
- [ ] Connect your business WhatsApp number (or create test number)
- [ ] Find & copy: **Phone Number ID** (save it somewhere)
- [ ] Find & copy: **Access Token** (save it somewhere safe)

**Example of what you'll copy:**
```
Phone Number ID: 123456789012345
Access Token: EAAB12345678XYZ...rest...ABC123
```

---

## PHASE 2: Update Configuration Files (5 minutes)

### File 1: Edit `.env` file
**Location:** `C:\Users\Himanshu Kumar\Downloads\Dubois-bots-main\.env`

**Find this:**
```
PORT=3000
WEBHOOK_VERIFY_TOKEN=change-me
SAMPLE_BUSINESS_WA_TOKEN=
```

**Replace with this** (use YOUR actual tokens):
```
PORT=3000
WEBHOOK_VERIFY_TOKEN=mysecuretoken123
SHUBHAM_BOT_WA_TOKEN=EAAB12345678XYZ...your-full-token
```

**SAVE FILE**

### File 2: Update Tenant Config
**Location:** `C:\Users\Himanshu Kumar\Downloads\Dubois-bots-main\tenants\advertisement-shubham.json`

**Find this line:**
```
"phoneNumberId": "REPLACE_WITH_PHONE_NUMBER_ID",
```

**Replace with YOUR Phone Number ID:**
```
"phoneNumberId": "123456789012345",
```

**SAVE FILE**

---

## PHASE 3: Test Locally (15 minutes)

### Step 1: Open PowerShell in project folder
```
Press: Ctrl + Shift + K  (opens terminal in VS Code)
OR Navigate to: C:\Users\Himanshu Kumar\Downloads\Dubois-bots-main\
```

### Step 2: Install dependencies
```powershell
npm install
```
**Wait for it to finish (takes 1-2 minutes)**

### Step 3: Run the bot
```powershell
npm run dev
```

**You should see:**
```
duruma-bot listening on port 3000
Loaded tenants: advertisement-shubham
```

✅ **If you see "advertisement-shubham" - STEP 3 PASSED!**

### Step 4: Send test message
- From WhatsApp, message your business number
- You should get: "Welcome to Advertisement with Shubham!..."
- Reply "1" - should see three products
- Reply "1" again - should confirm Website order

✅ **If messages work - LOCAL TESTING PASSED!**

---

## PHASE 4: Deploy to Production (20 minutes)

### Option A: Use Railway.app (RECOMMENDED - Easiest)

**Step 1: Create Railway Account**
- Go to https://railway.app
- Sign up (GitHub or Email)

**Step 2: Create Project**
- Click "New Project"
- Choose "Deploy from GitHub" (or upload your code)
- Select `Dubois-bots` repository

**Step 3: Add Environment Variables**
- In Railway dashboard → Variables tab
- Add these three:
  ```
  PORT = 3000
  WEBHOOK_VERIFY_TOKEN = mysecuretoken123
  SHUBHAM_BOT_WA_TOKEN = EAAB12345...your-token
  ```

**Step 4: Deploy**
- Click "Deploy" button
- Wait 2-3 minutes
- Get your URL (like: https://dubois-bots-prod.railway.app)

✅ **Copy this URL for next step**

---

## PHASE 5: Configure Webhook in Meta App (10 minutes)

### Step 1: Set Webhook URL
1. Go to Meta App Dashboard → WhatsApp → Settings
2. Find "Webhook" section
3. Click "Edit Callback URL"
4. Enter:
   - **Callback URL:** `https://your-railway-url.railway.app/webhook`
   - **Verify Token:** `mysecuretoken123` (same as WEBHOOK_VERIFY_TOKEN in .env)
5. Click "Verify and Save"

✅ **Should see "Subscription updated"**

### Step 2: Subscribe to Messages
1. In Webhook settings, check the box for "messages"
2. Click "Save"

✅ **Now messages will flow to your bot**

---

## PHASE 6: Final Testing (10 minutes)

### Test 1: Basic Message
- Message WhatsApp Business number
- Should get greeting ✅

### Test 2: Orders
- Reply "1"
- Should see: Websites (₹9k), Advertisements (₹3k), Bots (₹8k) ✅
- Reply "1" to select Website
- Should get: "Great, you'd like Website Development for INR 9000..." ✅

### Test 3: Support
- Send message again
- Reply "2"
- Should ask for your message ✅
- Send a test message
- Should get acknowledgement ✅

### Test 4: Back to Menu
- Send "menu"
- Should show greeting again ✅

**If all 4 tests pass: YOU'RE LIVE! 🎉**

---

## PHASE 7: Tell Shubham It's Live (2 minutes)

Send Shubham this message:

```
✅ Your WhatsApp Bot is LIVE!

What works now:
- Customers message your WhatsApp number
- They see your 3 services with prices
- They can place orders (you get notified)
- They can send support messages
- Available 24/7

Test it:
Have a friend send a message to your business WhatsApp number
They'll automatically see your services

Your subscription: [DATE] - [30 days later]
I'll remind you before renewal.

Questions? Call me anytime!
```

---

## TROUBLESHOOTING (If Something Breaks)

| Issue | Fix |
|-------|-----|
| "Loaded tenants: (none)" | Check `advertisement-shubham.json` exists in `tenants/` folder |
| Bot doesn't respond | Check WEBHOOK_VERIFY_TOKEN matches in both .env and Meta app |
| "Invalid token" error | Copy-paste your access token again (no spaces) |
| Messages not arriving | Go to Meta app → Webhooks → Check "messages" is selected |
| Old greeting shows | Make sure you saved the JSON file and restarted bot |
| Deployment fails | Check all 3 environment variables are set in Railway |

---

## IF YOU GET STUCK

**Message me with:**
1. What step you're on
2. What you see (error message or unexpected behavior)
3. Screenshot if possible

I'll help you fix it immediately.

---

## WHAT'S NEXT (After Going Live)

1. **Monitor:** Check bot logs for first 48 hours
2. **Collect Payment:** If not already paid
3. **Ask for Feedback:** How's it working? Any issues?
4. **Plan Upgrades:** Collect on features they want next
5. **Build Next Feature:** Most customers ask for payment integration
6. **Get Testimonial:** Ask for review to show future customers

---

## KEY FILES TO REMEMBER

1. `.env` - Your secret tokens (NEVER share publicly)
2. `tenants/advertisement-shubham.json` - Shubham's config
3. Railway app URL - Your live bot server
4. WEBHOOK_VERIFY_TOKEN - Your verification password

---

**You've got this! Start with PHASE 1 today. Keep me updated.** 🚀
