# 💎 Gem Blast — Match 3 Puzzle Game

A full-featured match-3 puzzle game with 500 levels, 25 worlds, power-ups, daily quests, achievements and leaderboard.

---

## 🚀 Deploy to GitHub Pages (Free Hosting)

### Step 1 — Upload to GitHub
1. Go to [github.com](https://github.com) and sign in (or create a free account)
2. Click **"New repository"** (green button)
3. Name it: `gemblast` (or anything you like)
4. Set visibility to **Public**
5. Click **"Create repository"**
6. Click **"uploading an existing file"**
7. Drag and drop ALL files from this folder:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icons/` folder (all icons inside)
   - `.github/` folder
8. Click **"Commit changes"**

### Step 2 — Enable GitHub Pages
1. Go to your repository → **Settings** → **Pages**
2. Under **Source**, select **"GitHub Actions"**
3. Wait ~1 minute for the deploy to finish
4. Your game will be live at:
   `https://YOUR-USERNAME.github.io/gemblast/`

---

## 📱 Install on Phone (PWA)

### Android
1. Open the GitHub Pages URL in **Chrome**
2. Tap the **three dots menu** → **"Add to Home Screen"**
3. Tap **"Add"** → the game appears as an app on your home screen!

### iPhone
1. Open the URL in **Safari**
2. Tap the **Share button** (square with arrow)
3. Tap **"Add to Home Screen"** → **"Add"**

---

## 🏪 Publish to Google Play Store

### Method: PWABuilder (No coding needed!)

1. **Make sure your GitHub Pages site is live** (see above)

2. Go to **[pwabuilder.com](https://www.pwabuilder.com)**

3. Enter your GitHub Pages URL:
   `https://YOUR-USERNAME.github.io/gemblast/`

4. Click **"Start"** — PWABuilder will analyze your app

5. Click **"Package for stores"** → **"Android"**

6. Click **"Generate Package"** → Download the `.apk` / `.aab` file

7. Go to **[play.google.com/console](https://play.google.com/console)**
   - Create a developer account ($25 one-time fee)
   - Create a new app
   - Upload the `.aab` file
   - Fill in app details, screenshots, description
   - Submit for review (~3-7 days)

### Method: PWABuilder for iOS App Store
Same steps but choose **"iOS"** in PWABuilder.
Requires a Mac and Apple Developer account ($99/year).

---

## 🎮 Game Features

- ✅ 500 levels across 25 unique worlds
- ✅ Classic & Timer game modes
- ✅ Special gems: 💣 Bomb, ⚡ Lightning, 🌈 Rainbow
- ✅ Obstacle tiles: 🧊 Ice, 🔒 Lock
- ✅ Power-ups earned through quests & achievements
- ✅ Daily quests (refreshes every day)
- ✅ 15 achievements with rewards
- ✅ XP & player leveling system
- ✅ 7-day streak tracker
- ✅ Leaderboard (local)
- ✅ Swipe & tap controls
- ✅ Sound effects
- ✅ Works offline (PWA)
- ✅ No purchases, no ads

---

## 📁 File Structure

```
gemblast/
├── index.html          ← The entire game
├── manifest.json       ← PWA configuration
├── sw.js               ← Service worker (offline support)
├── icons/              ← App icons (all sizes)
│   ├── icon-72.png
│   ├── icon-96.png
│   ├── icon-128.png
│   ├── icon-144.png
│   ├── icon-152.png
│   ├── icon-192.png
│   ├── icon-384.png
│   └── icon-512.png
└── .github/
    └── workflows/
        └── deploy.yml  ← Auto-deploy to GitHub Pages
```

---

Made with ❤️ using Claude
