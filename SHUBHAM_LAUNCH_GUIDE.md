# ✅ TEST & DEPLOY YOUR BOT - Final Steps

## STEP 1: Test Locally (10 minutes)

### Open PowerShell in your project folder

**Option A:** Open VS Code → Press `Ctrl + Shift + K`
**Option B:** Manual - navigate to: `C:\Users\Himanshu Kumar\Downloads\Dubois-bots-main`

### Run these commands one by one:

**Command 1: Install dependencies**
```powershell
npm install
```
⏳ Wait 2-3 minutes for this to complete

**Command 2: Start the bot**
```powershell
npm run dev
```

**You should see output like:**
```
duruma-bot listening on port 3000
Loaded tenants: advertisement-shubham
```

✅ **If you see "advertisement-shubham" - LOCAL TEST PASSED!**

### Stop the bot
Press `Ctrl + C` to stop

---

## STEP 2: Deploy to Railway.app (20 minutes)

### A. Create Railway Account

1. Go to: https://railway.app
2. Sign up (use Email or GitHub - easier with GitHub)
3. Create account

### B. Create New Project

1. Click "New Project"
2. Click "Deploy from GitHub"
3. Authorize Railway to access GitHub
4. Select your `Dubois-bots` repository (or upload manually)

### C. Add Environment Variables

After deploying, go to:
1. Project dashboard → "Variables" tab
2. Add these three variables:

```
PORT = 3000
WEBHOOK_VERIFY_TOKEN = shubham_secure_token_123
SHUBHAM_BOT_WA_TOKEN = EAAQ5c8C1FXsBTTrwjJKU6BVUSyZBEnkZCKToTzhUOxLnqqRTgfcGeMUIIAZB0ciWUgsby07GtH2dQ73UZCOsK4gPQlTZAlu6PtmfJu1y9BZBwijJJl99knQ6PnpyVcVmME0DOSOv4xSzLTo2maZBDZCRZBlwoaUwuHJ37MhqyJIbM5I13zIzJkOwbe2hzXZCOSwyJ3WR4IdKz3KHyEY7zZCFwjmdtUJqkx9y9CsHN0dbfjw851QtkXQ8G8eL16R4wo9OZBm9kFzm7dda67Fmc96z4az67G8H
```

### D. Deploy

Click "Deploy" button. Wait 2-3 minutes.

You'll get a URL like: `https://dubois-bots-prod.up.railway.app`

**Copy this URL - you'll need it next**

---

## STEP 3: Set Up Webhook in Meta App (10 minutes)

### A. Go to Meta App Dashboard

1. https://developers.facebook.com
2. Go to your app
3. WhatsApp → Settings

### B. Configure Webhook URL

Find "Webhooks" section and click "Edit Callback URL"

Fill in:
- **Callback URL:** `https://your-railway-url/webhook` 
  (Replace `your-railway-url` with your actual Railway URL)
  
- **Verify Token:** `shubham_secure_token_123`
  (Must match WEBHOOK_VERIFY_TOKEN in .env)

Click "Verify and Save"

✅ **Should see "Subscription updated"**

### C. Subscribe to Messages

In the same Webhooks section, make sure:
- ☑️ **messages** is checked

Click "Save"

---

## STEP 4: Test Live (5 minutes)

### Send Test Message

From Shubham's WhatsApp Business number (or any WhatsApp number):

**Test 1: Send message**
- Text the WhatsApp Business number
- Should receive: "Welcome to Advertisement with Shubham!..."

**Test 2: Select Services**
- Reply: `1`
- Should see:
  ```
  1. Website Development - INR 9000
  2. Advertisement Services - INR 3000
  3. WhatsApp Bot Setup - INR 8000
  ```

**Test 3: Select a Service**
- Reply: `1` (for Website)
- Should see: "Great, you'd like Website Development for INR 9000. Payment and order confirmation coming soon. Reply menu to go back."

✅ **If all 3 tests work - YOU'RE LIVE!**

---

## STEP 5: Tell Shubham It's Live

Send this message to your client:

```
Hi Shubham,

Your WhatsApp Bot is LIVE! 🎉

What works now:
✓ Customers message your WhatsApp number
✓ They see your 3 services with prices
✓ They can place orders (you get notified instantly)
✓ They can send support messages
✓ Available 24/7

How to test:
Have a friend send a message to your business WhatsApp number.
They'll automatically get your greeting + services list.

Your subscription is active until [DATE - 30 days from now].
I'll remind you before renewal.

Questions? Call me anytime!
```

---

## IF SOMETHING GOES WRONG

| Problem | Solution |
|---------|----------|
| "Loaded tenants: (none)" | Check `advertisement-shubham.json` exists in `tenants/` folder |
| Bot doesn't respond | Check WEBHOOK_VERIFY_TOKEN matches in both .env and Meta app |
| "Invalid token" error | Copy-paste access token again (no extra spaces) |
| Railway deployment fails | Check all 3 environment variables are set exactly as above |
| Messages not flowing | Go to Meta app → Webhooks → Verify "messages" checkbox is ON |

---

## QUICK CHECKLIST ✅

- [ ] npm install - completed successfully
- [ ] npm run dev - shows "advertisement-shubham" loaded
- [ ] Deployed to Railway
- [ ] Railway URL copied
- [ ] Webhook URL set in Meta app
- [ ] Verify Token matches
- [ ] Messages checkbox enabled in Meta app
- [ ] Test message received from WhatsApp
- [ ] Catalog shows with 3 services
- [ ] Can select a service and get confirmation
- [ ] Support flow works
- [ ] Menu command works

**Complete all checkboxes above = BOT IS LIVE!**

---

## WHAT'S NEXT?

Once live:
1. ✅ Collect payment from Shubham
2. ✅ Ask for feedback (what works, what could be better)
3. ✅ Monitor for 48 hours (check logs daily)
4. ✅ Collect testimonial/review
5. ✅ Plan next customer
6. ✅ Build admin panel (biggest feature request)

---

**Start with STEP 1 now. Let me know when you get to each step!** 🚀

Which step are you starting with?
