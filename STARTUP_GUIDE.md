# 🚀 NEXUS 2050 - STARTUP GUIDE

## 5-Minute Setup

### Step 1: Open Terminal/PowerShell
```
Windows: Win + R, type "cmd" or "powershell"
Mac: Cmd + Space, type "terminal"
Linux: Ctrl + Alt + T
```

### Step 2: Navigate to Project
```bash
cd "C:\Users\rosei\OneDrive\Desktop\NEWS WEBSITE IN 2050"
```

### Step 3: Install Dependencies (One-time)
```bash
npm install
```
This downloads all required libraries (~400MB). Takes 2-5 minutes.

### Step 4: Start Development Mode
```bash
npm run dev
```

Expected output:
```
🚀 NEXUS Server running on http://localhost:3001
FS watcher failed to start
  VITE v4.4.0  ready in 234 ms

  ➜  Local:   http://localhost:5173/
  ➜  press h to show help
```

### Step 5: Open Browser
Click the link or go to: **http://localhost:5173**

---

## ✨ What You'll See

1. **Loading Screen** - Brief "Initializing NEXUS..." message
2. **Dark Theme with Neon Accents** - Midnight Glass aesthetic
3. **Data Nebula Background** - Animated particle effect
4. **Header** - Time, verification score, settings
5. **Core Story** - Large featured article with verification badge
6. **Perspective Spokes** - 6 secondary story tiles
7. **Ad Sidebar** - 3 contextual ads on the right

---

## 🎮 Interactive Features

### Click Actions
- **Click any story tile** → Opens full article in modal
- **Click dismiss (✕)** on ads → Hides that ad
- **Close button (✕)** in article modal → Returns to homepage
- **"Read Full Story" button** → Opens article view

### Responsive Behavior
- **Resize window** → Layout adapts (tablet/mobile view)
- **Scroll** → Smooth content navigation

### Visual Feedback
- **Hover on tiles** → Glow effect activates
- **Hover on buttons** → Color change
- **Ad hover** → Border highlights

---

## 🛑 To Stop the Server

Press `Ctrl + C` in the terminal.

---

## 📱 Test Responsive Design

### Chrome DevTools
1. Open Chrome
2. Right-click → **Inspect** (or F12)
3. Click mobile icon (top-left of DevTools)
4. Select device: iPhone, iPad, Galaxy S5, etc.
5. Refresh page

---

## 📊 View API Responses

### Method 1: Chrome DevTools Network Tab
1. F12 → Network tab
2. Reload page
3. Click **homepage** request
4. View Response to see JSON data

### Method 2: Direct API Call
```
http://localhost:3001/api/homepage
http://localhost:3001/api/health
```

---

## ⚠️ Common Issues & Fixes

### Issue: "Port 3001 already in use"
**Fix:** Another app is using that port. Kill it:
```bash
# Windows PowerShell (Admin):
Get-Process -Id (Get-NetTCPConnection -LocalPort 3001).OwningProcess | Stop-Process -Force

# Mac/Linux:
lsof -i :3001 | grep LISTEN | awk '{print $2}' | xargs kill -9
```

### Issue: "Module not found" or dependency error
**Fix:**
```bash
rm -rf node_modules package-lock.json
npm install
```

### Issue: Browser shows blank page
**Fix:**
1. Open DevTools (F12)
2. Check Console tab for red errors
3. Check Network tab for failed requests
4. Refresh page (Ctrl+R)
5. Hard refresh (Ctrl+Shift+R)

### Issue: API not responding
**Fix:**
1. Ensure backend is running: "🚀 NEXUS Server running..." message visible
2. Check if it says `http://localhost:3001` is correct
3. Try visiting `http://localhost:3001/api/health` in browser
4. Should show JSON like: `{"status":"healthy",...}`

---

## 🎨 File Structure You Should Know

```
src/
├── App.jsx                    ← Main component
├── App.css                    ← All styling
├── components/
│   ├── Header.jsx             ← Navigation bar
│   ├── CoreStory.jsx          ← Featured story
│   └── PerspectiveSpokes.jsx  ← Story grid
└── store/
    └── store.js               ← State management

server/
└── index.js                   ← Backend API
```

---

## 🔧 Customization Quick Tips

### Change Colors
Edit `src/App.css` - look for CSS variables at the top:
```css
:root {
  --pulse-blue: #00D9FF;  /* Change this hex code */
  --kinetic-amber: #FFB800;
  --bio-green: #00FF88;
}
```

### Change Story Content
Edit `server/index.js`, function `generateMockStories()`:
```javascript
const headlines = [
  'Your custom headline here',
  'Another headline',
  // ...
];
```

### Change Particle Effect
Edit `src/components/DataNebula.jsx`:
```javascript
const particleCount = 350;  // Increase/decrease this
```

### Adjust Animations
Edit `src/App.css`:
```css
--transition-fast: 150ms ease-in-out;    /* Faster/slower */
--transition-normal: 300ms ease-in-out;
```

---

## 📈 Performance Check

### Measure Core Web Vitals
1. F12 → Lighthouse tab
2. Click "Analyze page load"
3. View scores for:
   - **First Contentful Paint (FCP)**
   - **Largest Contentful Paint (LCP)**
   - **Cumulative Layout Shift (CLS)**

---

## 🚀 Next Steps

### Build for Production
```bash
npm run build
npm run preview
```

### Deploy to Vercel (Free, 5 minutes)
1. Push to GitHub
2. Go to [vercel.com](https://vercel.com)
3. Import repository
4. Deploy button
5. Your app is live!

### Add Eye-Tracking
See `README.md` section "Extending the Platform" → Eye-Tracking Integration

### Add Haptic Feedback
Create `src/utils/haptics.js` and import as needed

---

## 📞 Quick Reference

| Command | Purpose |
|---------|---------|
| `npm run dev` | Start both servers |
| `npm run build` | Production build |
| `npm run preview` | Test production build |
| `Ctrl + C` | Stop servers |
| `npm install` | Install dependencies |
| `npm run lint` | Check code style |

---

## 🎯 Test Checklist

- [ ] Homepage loads (<3 seconds)
- [ ] Data Nebula animates smoothly
- [ ] Click story tile → Modal opens
- [ ] Close modal → Back to homepage
- [ ] Hover effects work (glow on tiles)
- [ ] Ads display in sidebar
- [ ] Dismiss ad button works
- [ ] Window resize → Layout adapts
- [ ] No red errors in console
- [ ] API health check works: `http://localhost:3001/api/health`

---

## 🎓 Learning Resources

If you want to extend the code:
- **React**: https://react.dev/learn
- **CSS**: https://mdn.mozilla.org/en-US/docs/Web/CSS
- **JavaScript**: https://mdn.mozilla.org/en-US/docs/Web/JavaScript
- **API Design**: https://expressjs.com/

---

**Happy exploring! 🚀**

For full documentation, see `README.md` and `Design_Specification_2050_News_Platform.md`
