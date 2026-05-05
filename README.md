# Wealth OS — PWA Deployment Guide

## What's in this folder
- `index.html` — The full app (roadmap + debt tracker + rental analyzer)
- `manifest.json` — Makes it installable as a phone app
- `sw.js` — Service worker (enables offline use)
- `README.md` — This file

---

## Deploy to your phone in 5 minutes (FREE)

### Step 1 — Create a free Vercel account
Go to: https://vercel.com
Sign up with your email or GitHub account.

### Step 2 — Deploy the app

**Option A — Drag & Drop (Easiest)**
1. Go to https://vercel.com/new
2. Click "Browse" or drag this entire folder into the upload area
3. Click Deploy
4. Vercel gives you a free URL like: `https://wealth-os-abc123.vercel.app`

**Option B — GitHub (Best for updates)**
1. Create a free GitHub account at https://github.com
2. Create a new repository called `wealth-os`
3. Upload these files to it
4. Go to vercel.com → New Project → Import from GitHub
5. Select your repo → Deploy

---

## Add to your iPhone home screen
1. Open Safari on your iPhone
2. Go to your Vercel URL
3. Tap the Share button (box with arrow pointing up)
4. Scroll down and tap **"Add to Home Screen"**
5. Tap **Add**

The app now appears on your home screen like a real app. No App Store needed.

## Add to Android home screen
1. Open Chrome on your Android
2. Go to your Vercel URL
3. Tap the 3-dot menu (top right)
4. Tap **"Add to Home screen"**
5. Tap Add

---

## Features
✅ Works offline after first load
✅ Your milestone checkboxes are saved locally on your phone
✅ Debt tracker with month simulator
✅ Rental property cash flow analyzer
✅ Full 4-phase wealth roadmap

---

## Need icons?
For the app icon on your home screen, you can use any image.
Rename it `icon-192.png` and `icon-512.png` and add to the folder.
Free icon generators: https://favicon.io or https://realfavicongenerator.net
