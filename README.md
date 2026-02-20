# QWS — Waterfall Budget System
## Frederick Quashie · Personal Edition

---

## What's in this folder

```
qws-vercel/
  index.html    ← The entire app (one file, no build needed)
  vercel.json   ← Vercel deployment config
  README.md     ← This file
```

---

## Deploy to Vercel (3 steps, takes 2 minutes)

### Option A — Drag and Drop (Easiest)
1. Go to **https://vercel.com** and sign up (free)
2. Click **Add New → Project**
3. Choose **"Browse"** and upload this entire `qws-vercel` folder
4. Click **Deploy**
5. You get a live URL like `https://qws-abc123.vercel.app`

### Option B — via GitHub (Best for updates)
1. Create a free GitHub account at github.com
2. Create a new repository called `qws-budget`
3. Upload the files in this folder to that repo
4. Go to vercel.com → New Project → Import from GitHub
5. Select your `qws-budget` repo → Deploy
6. Every time you update files on GitHub, Vercel auto-redeploys

---

## Use it on iPhone (like an app)

Once deployed:
1. Open Safari on your iPhone
2. Go to your Vercel URL
3. Tap the **Share button** (box with arrow)
4. Tap **"Add to Home Screen"**
5. It appears as an icon on your home screen — works like an app

---

## Excel Integration

### Export Data
Settings tab → **Export to Excel**
Downloads a .xlsx with 4 sheets:
- **Expenses** — every expense with date, stream, category, amount, note
- **Streams** — all your disbursement streams
- **Category Summary** — totals by category with percentages
- **Blocking Analysis** — per-stream blocking frequency

### Import Expenses from Excel
1. Settings tab → **Get Template** — downloads a blank template
2. Fill it in with your data
3. Settings tab → **Import from Excel** — pick your filled file
4. Expenses are imported and streams auto-created if they don't exist

### Template format
| Date | Stream Name | Category | Amount | Note |
|------|------------|----------|--------|------|
| 2025-01-15 | Weekly Groceries | Food & Groceries | 250 | Shoprite |

---

## All features from your Replit app

✅ Stream cards with cup visualisation (FIFO waterfall)  
✅ 3-cycle blocking rule — per stream, independent  
✅ Recurring streams (daily / weekly / monthly)  
✅ Manual disbursement streams  
✅ Expense logging with 16 standard categories  
✅ Expense list with delete  
✅ Stream delete with confirmation modal  
✅ 14-day schedule view  
✅ Insights: donut chart, bar chart  
✅ Blocking frequency analysis per stream  
✅ Personalised recommendations for Frederick  
✅ Gamification: Drops counter + badges (Seedling → Ocean)  
✅ Account balance tracker with progress bar  
✅ Currency setting  
✅ API integration settings  
✅ Excel export (4 sheets)  
✅ Excel import  
✅ Excel template download  
✅ Works on iPhone via Safari PWA  
✅ One file — no server, no build step, no maintenance  

---

## Data storage

Data lives in your browser's localStorage — it persists as long as you use
the same browser on the same device. If you want it to follow you to any
device, let me know and I can add Supabase cloud sync.
