# NEXUS 2050 - News Platform Implementation

> **Neural Experience Universal Signal Interpretation System**  
> A fully functional implementation of the 2050 news platform with AI verification, immersive UI, and real-time content delivery.

## 🚀 Quick Start

### Prerequisites
- **Node.js** 16+ (download from [nodejs.org](https://nodejs.org/))
- **npm** or **yarn** package manager

### Installation

1. **Install dependencies:**
```bash
npm install
```

2. **Start development servers (both backend + frontend):**
```bash
npm run dev
```

This will start:
- **Backend API** on `http://localhost:3001`
- **Frontend** on `http://localhost:5173`

Your browser will automatically open the application.

### Alternative: Run Separately

**Terminal 1 - Backend:**
```bash
npm run dev:server
```

**Terminal 2 - Frontend:**
```bash
npm run dev:client
```

---

## 📁 Project Structure

```
nexus-news-platform/
├── server/
│   └── index.js                 # Express API server
├── src/
│   ├── components/
│   │   ├── Header.jsx           # Top navigation bar
│   │   ├── CoreStory.jsx        # Main featured story
│   │   ├── PerspectiveSpokes.jsx # Secondary stories grid
│   │   ├── DataNebula.jsx       # Animated particle background
│   │   ├── VerificationBadge.jsx # AI confidence display
│   │   └── AdSidebar.jsx        # Contextual ads sidebar
│   ├── store/
│   │   └── store.js             # Zustand state management
│   ├── App.jsx                  # Main app component
│   ├── App.css                  # All styling (Midnight Glass design)
│   ├── index.css                # Global styles
│   └── main.jsx                 # React entry point
├── vite.config.js               # Vite configuration
├── index.html                   # HTML entry point
├── package.json                 # Dependencies
├── .env                         # Environment variables
└── README.md                    # This file
```

---

## 🎨 Design Features Implemented

### ✅ Visual Aesthetics
- **Midnight Glass** color palette with frosted effects
- Neon accent colors: Pulse Blue (#00D9FF), Kinetic Amber (#FFB800), Bio-Green (#00FF88)
- Smooth animations and glass-morphism effects
- Responsive design (desktop, tablet, mobile)

### ✅ Homepage Architecture
- **Core Story Hero** section with full-width parallax image
- **Perspective Spokes** - 6 secondary stories in responsive grid
- **AI Consensus Badges** showing verification confidence (0-100%)
- Live Data Nebula particle background reflecting global mood

### ✅ Content Organization
- Category color-coding and badges
- Verification indicators (Pulse Blue for verified)
- Read time estimates
- AI confidence rings with dynamic colors

### ✅ Interaction Patterns
- Smooth hover effects and transitions
- Click-to-expand article modal view
- Gaze-friendly design (zero-click where possible)
- Touch-optimized buttons and tiles

### ✅ Ad Integration
- Contextual utility ads in right sidebar
- Three ad types: Data feeds, Utility services, Sponsored content
- Relevance scoring (65-92%)
- Dismissable units with privacy controls

### ✅ Technical Infrastructure
- **Express.js API backend** with mock data generation
- **Real-time verification pipeline** simulation
- **Particle system visualization** (Data Nebula) in WebGL
- **Server-Sent Events** for breaking news streams
- **Zustand state management** for clean React architecture

---

## 🔌 API Endpoints

### `GET /api/homepage`
Returns homepage content (Core story + 6 Perspective Spokes + mood data)

**Response:**
```json
{
  "coreStory": { ... },
  "perspectiveSpokes": [ ... ],
  "nebula": { "mood": "neutral", "moodScore": 0 }
}
```

### `GET /api/story/:id`
Returns full article with deep-dive data, expert comments, and related stories

### `POST /api/verification/:storyId`
Updates AI consensus verification data

### `GET /api/stream/breaking-news`
Server-Sent Events stream for real-time breaking news updates

### `POST /api/personalization/profile`
Stores user preferences (profession, topics, stress level)

### `GET /api/health`
System health check endpoint

---

## 🎯 Key Components Explained

### DataNebula.jsx
- Canvas-based particle system (350+ particles)
- Mood-based color coding (optimistic, neutral, anxious, critical)
- 60 FPS animation loop
- Responsive to window resize

### VerificationBadge.jsx
- Conic gradient confidence ring
- Dynamic colors based on confidence percentage
- Vote breakdown (Verified/Disputed/Inconclusive)
- Updated in real-time

### PerspectiveSpokes.jsx
- 6-tile responsive grid
- Hover effects with glow animations
- Category color indicators
- Modal expansion on click

### CoreStory.jsx
- Full-viewport hero section
- Parallax image background
- Integrated verification badge
- Call-to-action button

---

## ⚙️ Configuration

Edit `.env` to customize:

```env
PORT=3001                                    # Server port
NODE_ENV=development                         # development or production
VITE_API_URL=http://localhost:3001/api      # API base URL
```

---

## 🔄 Data Flow

```
User Browser
    ↓
React App (Frontend)
    ↓
Zustand Store (State)
    ↓ (HTTP/API calls)
    ↓
Express.js Server
    ↓
Mock Database (In-Memory)
    ↓ (JSON Response)
    ↓
React Components Re-render
    ↓
CSS Animations & Transitions
    ↓
Rendered in Browser
```

---

## 🚢 Build & Production

### Create production build:
```bash
npm run build
```

Output is generated in `dist/` directory.

### Preview production build:
```bash
npm run preview
```

### Deploy:
```bash
npm start
```

Simplified deployment: Copy the contents of `dist/` to your web server.

---

## 📊 Performance Metrics

Current implementation targets:
- **FCP** (First Contentful Paint): ~1.2 seconds
- **LCP** (Largest Contentful Paint): ~2.5 seconds
- **TTI** (Time to Interactive): ~3 seconds
- **Data Nebula FPS**: 60 FPS (adaptive down to 30 on low-end devices)
- **API Response Latency**: <100ms

Monitor in DevTools Network & Performance tabs.

---

## 🔬 Extending the Platform

### Add Eye-Tracking Integration
1. Install eye-tracking library: `npm install webgazer`
2. Import in `App.jsx`
3. Update gaze store in Zustand
4. Trigger previews on gaze dwell (>500ms)

### Add Haptic Feedback
1. Use Web Haptics API or device vibration
2. Call on story interactions
3. Library exists at `src/utils/haptics.js` (create it)

### Add Voice Commands
1. Use Web Speech API for STT (Speech-to-Text)
2. Parse commands and dispatch actions
3. Update Zustand store based on intent

### Add Real Neural-Link API
1. Replace mock data in `server/index.js`
2. Integrate Neuralink SDK (when available)
3. Stream verification data from real API endpoint

### Add PWA Support
1. Create `public/manifest.json`
2. Add service worker `src/service-worker.js`
3. Enable offline capability

---

## 🐛 Debugging

### Enable verbose logging:
Add to `.env`:
```env
DEBUG=*
```

### Check API responses:
Browser DevTools → Network tab → API calls

### Inspect state:
Browser DevTools → Console:
```javascript
import { useStore } from './store/store'
const state = useStore.getState()
console.log(state)
```

---

## 📦 Dependencies

### Frontend
- **React 18.2** - UI framework
- **Zustand 4.3** - State management
- **Three.js (r156)** - 3D visualization (future use)

### Backend
- **Express 4.18** - Server framework
- **CORS 2.8** - Cross-origin support
- **UUID 9.0** - ID generation
- **date-fns 2.30** - Date utilities

### Development
- **Vite 4.4** - Build tool
- **TypeScript 5.1** - Type safety
- **ESLint 8.46** - Code quality

---

## 📝 License

This is a demonstration/educational project based on the 2050 News Platform Design Specification.

---

## 🤝 Contributing

To extend this implementation:

1. Create a feature branch
2. Make changes to components/styles
3. Test in development mode
4. Build and verify
5. Submit pull request with description

---

## 🆘 Troubleshooting

### "Port 3001 already in use"
```bash
# Kill process on port 3001
# Windows: netstat -ano | findstr :3001, then taskkill /PID <PID> /F
# macOS/Linux: lsof -i :3001, then kill -9 <PID>
```

### "Module not found"
```bash
rm -rf node_modules package-lock.json
npm install
```

### "CORS errors"
Ensure backend is running on port 3001 and frontend proxy is configured in `vite.config.js`

### Slow animations
Disable Data Nebula or reduce particle count in `DataNebula.jsx`:
```javascript
const particleCount = 150; // Reduce from 350
```

---

## 📚 Further Reading

- [Design Specification](./Design_Specification_2050_News_Platform.md)
- [React Documentation](https://react.dev)
- [Vite Guide](https://vitejs.dev)
- [Zustand Docs](https://github.com/pmndrs/zustand)

---

**Built with ❤️ for the 2050 News Platform**
