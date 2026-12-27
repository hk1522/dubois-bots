# ✅ STEP-BY-STEP: Setup "Advertisement with Shubham" WhatsApp Bot

## CLIENT DETAILS
- **Business Name:** Advertisement with Shubham
- **Products:**
  - Websites: ₹9,000
  - Advertisements: ₹3,000
  - WhatsApp Bots: ₹8,000
- **Greeting:** "Welcome to Advertisement with Shubham! Reply 1 for Our Services, 2 for Support."

---

## PHASE 1: Get WhatsApp Business API Credentials (1-2 hours)

### Step 1: Create Meta Developer Account
1. Go to https://developers.facebook.com
2. Click "Get Started"
3. Create account (use business email)
4. Verify email

### Step 2: Create WhatsApp Business App
1. After login, click "My Apps" (top right)
2. Click "Create App"
3. Choose "Business" type
4. App Name: "Advertisement with Shubham Bot"
5. Click "Create App"

### Step 3: Add WhatsApp Product
1. In the app dashboard, click "Add Product"
2. Find "WhatsApp" product
3. Click "Set Up"
4. Choose "WhatsApp Business API"

### Step 4: Get Your Phone Number
**IMPORTANT:** You need a WhatsApp Business phone number

**Option A: Use Existing Business Number** (Best)
- If Shubham has a business WhatsApp number, use that
- Meta will verify it in the app

**Option B: Get New Business Number** (Also works)
- Meta lets you create a test number during setup
- Perfect for MVP phase

### Step 5: Get Your Credentials
After WhatsApp setup, you'll see:

**You need to find and copy:**
1. **Phone Number ID** (looks like: 123456789012345)
   - In WhatsApp settings → Phone numbers
   - Click your number, copy the "Phone number ID"

2. **Access Token** (looks like: EAABaBAC1Z8kBAxxx...long string)
   - Settings → App Roles
   - Create a "System User" account
   - Generate access token for this user
   - Copy the entire token

**Save these somewhere safe** (you'll need them in Step 2)

---

## PHASE 2: Create Tenant Configuration (10 minutes)

### Step 1: Create Configuration File

In your project folder, navigate to: `tenants/`

Create a NEW file called: `advertisement-shubham.json`

Copy this content and REPLACE the values:

```json
{
  "id": "advertisement-shubham",
  "displayName": "Advertisement with Shubham",
  "greeting": "Welcome to Advertisement with Shubham! Reply 1 for Our Services, 2 for Support.",
  "logoUrl": "https://via.placeholder.com/150?text=Ad+Shubham",
  "phoneNumberId": "REPLACE_WITH_PHONE_NUMBER_ID",
  "accessTokenEnv": "SHUBHAM_BOT_WA_TOKEN",
  "catalog": [
    { "sku": "WEBSITE", "name": "Website Development", "priceKes": 9000 },
    { "sku": "ADVERTISEMENT", "name": "Advertisement Services", "priceKes": 3000 },
    { "sku": "WHATSAPP_BOT", "name": "WhatsApp Bot Setup", "priceKes": 8000 }
  ]
}
```

**What to replace:**
- `REPLACE_WITH_PHONE_NUMBER_ID` → Your Phone Number ID from Step 5 above
- Leave `accessTokenEnv` as is (we'll set this in next step)

**SAVE THIS FILE**

---

## PHASE 3: Set Up Environment Variables (5 minutes)

### Step 1: Edit .env File

Open: `C:\Users\Himanshu Kumar\Downloads\Dubois-bots-main\.env`

It should look like:
```
PORT=3000
WEBHOOK_VERIFY_TOKEN=change-me
SAMPLE_BUSINESS_WA_TOKEN=
```

### Step 2: Add Shubham's Token

Add two lines (replace with your values):
```
WEBHOOK_VERIFY_TOKEN=your-secure-webhook-token-here
SHUBHAM_BOT_WA_TOKEN=EAAB...your-long-access-token-here
```

**Example of complete .env:**
```
PORT=3000
WEBHOOK_VERIFY_TOKEN=mysecuretoken123!@#
SHUBHAM_BOT_WA_TOKEN=EAABT123ABC456XYZ789...
```

**SAVE THIS FILE**

---

## PHASE 4: Test Locally (15 minutes)

### Step 1: Install Dependencies
Open PowerShell in your project folder and run:
```powershell
npm install
```

### Step 2: Run the Bot
```powershell
npm run dev
```

You should see output like:
```
duruma-bot listening on port 3000
Loaded tenants: advertisement-shubham
```

**If you see "Loaded tenants: advertisement-shubham" ✅ You're good!**

### Step 3: Test the Bot

You need to test using the WhatsApp Business app or simulator.

**Option A: Use Your Personal WhatsApp** (Easiest for testing)
1. Message the WhatsApp Business number you created
2. You should get the greeting back
3. Reply "1" for Services
4. You should see the catalog
5. Reply "1" to select Website
6. Should confirm order

**Option B: Use Meta's Test Interface** (In Facebook App)
- Settings → Phone Numbers
- Click "Send test message"
- Send a test to your phone number

If messages work: ✅ Local testing complete!

---

## PHASE 5: Deploy to Production (20 minutes)

### Step 1: Choose Hosting (I recommend Railway.app - easiest)

Go to: https://railway.app

1. Sign up (use email or GitHub)
2. Create new project
3. Select "Deploy from GitHub" (or upload your code)
4. Connect your Dubois-bots repository

### Step 2: Set Environment Variables

In Railway dashboard:
1. Go to your project
2. Click "Variables" tab
3. Add these environment variables:
```
PORT=3000
WEBHOOK_VERIFY_TOKEN=your-secure-webhook-token-here
SHUBHAM_BOT_WA_TOKEN=your-access-token-here
```

### Step 3: Deploy

Click "Deploy" button. Wait 2-3 minutes.

You'll get a URL like: `https://yourapp.up.railway.app`

**Copy this URL - you'll need it next**

---

## PHASE 6: Set Up Webhook in Meta App (15 minutes)

### Step 1: Configure Webhook URL

1. Go to Meta App Dashboard (developers.facebook.com)
2. Go to WhatsApp → Settings
3. Find "Webhook" section
4. Click "Edit Callback URL"
5. Enter:
   - **Callback URL:** `https://yourapp.up.railway.app/webhook`
   - **Verify Token:** (the same token you put in .env as WEBHOOK_VERIFY_TOKEN)
6. Click "Verify and Save"

**You should see:** "Subscription updated"

### Step 2: Subscribe to Messages

1. In Webhook settings, scroll down to "Webhooks fields"
2. Make sure "messages" is checked ✓
3. Click "Save"

**You should see messages flowing now!**

---

## PHASE 7: Test Live Deployment (10 minutes)

### Step 1: Send a Test Message

From Shubham's WhatsApp number (or any number):
- Message the WhatsApp Business number
- Should get automatic greeting back ✅

### Step 2: Test All Flows

**Test Flow 1 - Orders:**
- Send message
- Get greeting
- Reply "1"
- See catalog (Websites, Advertisements, Bots)
- Reply "1" to select Website
- Get order confirmation ✅

**Test Flow 2 - Support:**
- Send message
- Get greeting
- Reply "2"
- Bot asks for message
- Send a test support message
- Get acknowledgement ✅

**Test Flow 3 - Menu:**
- Send "menu"
- Get greeting again ✅

If all three work: **YOU'RE LIVE! 🎉**

---

## PHASE 8: Handoff to Client (10 minutes)

### What to Tell Shubham:

```
Your WhatsApp Bot is LIVE! 🎉

Here's what works:
✓ Customers can message your WhatsApp number
✓ They see your products and prices
✓ They can place orders (you get notified)
✓ They can send support messages
✓ Available 24/7 (even when you're offline)

How to test:
1. Have a friend message your business number
2. They'll see the greeting + products
3. They can browse and order

What comes next (optional upgrades):
- Payment integration ($$ more per month)
- Admin panel (edit products without asking me)
- Analytics dashboard (see how many orders)

Any questions? Call/message me anytime.

Your bot is paid through [DATE].
I'll send you a renewal reminder 1 week before.
```

---

## TROUBLESHOOTING (Common Issues)

| Problem | Solution |
|---------|----------|
| "Loaded tenants: (none)" | Check your JSON file is in `tenants/` folder and named correctly |
| Bot doesn't respond to messages | Check WEBHOOK_VERIFY_TOKEN in .env matches Meta app setting |
| "Invalid access token" error | Verify SHUBHAM_BOT_WA_TOKEN is complete and correct |
| Messages not coming through | Check webhook is pointing to correct URL and messages field is subscribed |
| Catalog doesn't show | Check JSON has correct "catalog" array with proper format |

---

## NEXT STEPS (After Going Live)

1. **Collect Payment** (if not already done)
2. **Set Renewal Reminder** (make calendar note for 30 days)
3. **Monitor for Issues** (check logs daily for first week)
4. **Collect Testimonial** (ask Shubham for feedback/review)
5. **Plan Next Feature** (ask what they'd like added)

---

## FILES TO DOUBLE-CHECK

Before going live, verify these files exist:

✅ `C:\Users\Himanshu Kumar\Downloads\Dubois-bots-main\.env`
   - Has WEBHOOK_VERIFY_TOKEN
   - Has SHUBHAM_BOT_WA_TOKEN

✅ `C:\Users\Himanshu Kumar\Downloads\Dubois-bots-main\tenants\advertisement-shubham.json`
   - Has correct phoneNumberId
   - Has correct accessTokenEnv
   - Has correct catalog items

✅ Deployment
   - Railway app is running
   - Webhook URL is set in Meta app
   - Test message received

---

**You're ready! Follow these steps in order. I'm here if you get stuck on any step.** 🚀
