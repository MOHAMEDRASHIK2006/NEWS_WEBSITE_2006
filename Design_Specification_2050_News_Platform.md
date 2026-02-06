# 2050 News Platform: Comprehensive Design Specification

**Version:** 1.0  
**Date:** February 2026  
**Platform Name:** NEXUS (Neural Experience Universal Signal Interpretation System)

---

## Executive Summary

NEXUS is a neural-integrated news platform that reimagines information consumption through immersive visual interfaces, AI-verified content, and gesture-based interaction. This specification establishes an actionable blueprint for creating a futuristic, accessible news experience that leverages neural-links, eye-tracking, haptic feedback, and distributed data verification. The platform prioritizes user agency, content integrity, and cognitive load optimization throughout all technical infrastructure.

---

## 1. Visual Aesthetics & Design Language

### 1.1 Core Aesthetic: "Midnight Glass"

**Definition:** A design paradigm combining translucent blacks with frosted-glass effects, creating visual depth through intentional layering and an immersive experience of looking through refined, elegantly curved surfaces into infinite space.

**Color Palette:**

| Color Name | Hex Code | Primary Use | Alpha Settings |
|-----------|----------|------------|-----------------|
| Midnight Base | #0A0E27 | Primary background | 100% / 85% (layered) |
| Frosted Glass | #1A1F3A | Secondary surfaces | 40-60% transparency |
| Deep Void | #000000 | Contrast elements | 100% |
| Pulse Blue | #00D9FF | Verified content indicators | 60-100% dynamic |
| Kinetic Amber | #FFB800 | Opinion/commentary flags | 70% static, 100% on interaction |
| Bio-Green | #00FF88 | Environmental/climate data | 50-80% pulsing |
| Neural White | #F0F0F5 | Typography & high contrast | Variable based on context |

**Visual Effects:**

- **Frosted Blur:** 8–12 pixel Gaussian blur applied to background layers behind content surfaces
- **Glow Emanation:** Neon accent colors emit a 20–40 pixel soft glow (color-dependent intensity)
- **Glass Keying:** Semi-transparent surfaces (25–45 percent opacity) reveal background data beneath, creating layered visual information hierarchy
- **Neon Stroke:** 1–2 pixel accent borders around key elements using Pulse Blue or Kinetic Amber
- **Depth Layering:** 5–7 distinct z-axis levels with shadows calculated for three-dimensional depth perception

**Typography:**

- **Headlines:** Geometric sans-serif (e.g., "Orbitron", "IBM Plex Mono Bold"), all capitals at 36–48 pixels, 1.2 letter-spacing
- **Body Text:** Clean sans-serif (e.g., "Inter", "Roboto"), 16–18 pixels at 1.5 line height, 55–75 characters per line
- **Data Labels:** Monospace font (e.g., "Courier Prime") at 12–14 pixels for technical and numerical information
- **Micro-interactions:** Italic accent typography for verification badges and timestamps

**Glassmorphism Implementation:**

```
Layer Structure:
├── Deep Void Background (Static or Data Nebula)
├── Frosted Glass Surface (30-40% opacity, 10px blur)
├── Content Layer (Midnight Glass base + accent borders)
├── Interactive Overlay (Touch/Gaze sensitive, Pulse effects)
└── Status/Metadata Layer (Verification badges, timestamps)
```

### 1.2 Data Nebula Background System

**Visual Composition:**
- Real-time particle system with 300-500 animated particles
- Each particle represents aggregated global data points: weather, social sentiment, and market movements.
- Colors shift based on content context: warm tones for market/business news, cool tones for political content, green for climate
- Particles move in orbital patterns reflecting network topology and data flow

**Mood State Indicators:**
- **Optimistic State:** Particles drift upward; increased brightness; Pulse Blue dominance (70 percent of particles)
- **Anxious State:** Erratic particle movement; increased Kinetic Amber presence; pulsing intensity
- **Neutral State:** Steady orbital motion; balanced color distribution
- **Critical State:** Red accent (#FF4444) particles enter; increased density; accelerated motion

**Technical Specification:**
- WebGL-based renderer with shader-driven particle systems
- Update frequency: 60 frames per second for smooth motion
- GPU-accelerated transformation for sub-2ms computation
- Adaptive particle density based on device performance (300 particles minimum, 500+ on high-end devices)

---

## 2. Homepage Architecture

### 2.1 The Core Story Model

**Structural Paradigm:** Replace traditional linear feeds with a "Core + Spokes" model where the user's initial experience centers on one primary story with contextual perspectives orbiting around it.

**Architecture Layers:**

```
HOMEPAGE STRUCTURE:
┌─────────────────────────────────────────┐
│         HEADER BAR (Minimal)            │
│    Navigation | Time | Verification %   │
├─────────────────────────────────────────┤
│                                         │
│           CORE STORY HERO               │
│     (Centered, Full-Width, 60vh)        │
│                                         │
│   [AI Consensus Badge] [Source Chain]   │
├─────────────────────────────────────────┤
│                                         │
│         PERSPECTIVE SPOKES              │
│    (6-8 orbiting tiles in 2x3/2x4)     │
│                                         │
│  [Story 1]  [Story 2]  [Story 3]       │
│  [Story 4]  [Story 5]  [Story 6]       │
│                                         │
├─────────────────────────────────────────┤
│    CONTEXTUAL ADS (Right sidebar, 3 slots)    │
│    [Ad Unit 1 - Relevant to Core]       │
│    [Ad Unit 2 - Tertiary Relevance]     │
│    [Ad Unit 3 - System/Utilities]       │
└─────────────────────────────────────────┘
```

**Core Story Hero Section:**

- **Dimensions:** Full viewport width, 55-65% of viewport height
- **Content Layers:**
  - Hero Image/Video (dynamic parallax at scroll depth 0-20%)
  - Headline (48px, all-caps, Midnight Glass base with Pulse Blue accent border)
  - Subheading (24px, 800 weight, supporting context)
  - AI Consensus Badge (see Section 4.2)
  - First 100-150 words of story with "Read Full" CTA
  
- **Verification Visual:**
  - Confidence percentage displayed as animated ring gauge in top-right corner
  - Gauge color: Pulse Blue (80-100% confidence), Kinetic Amber (60-79%), Red (<60%)
  - Ring thickness: 8px, rotates smoothly as confidence updates

### 2.2 Perspective Spokes Layout

**Grid System:**
- 6 stories in 2x3 grid on tablet/desktop (adaptive to 2 columns on mobile)
- Each tile: 320x240px on desktop (responsive)
- Gap between tiles: 24px
- Tiles arranged in orbital pattern visually (slight rotation/scale variation)

**Spoke Tile Anatomy:**
```
┌────────────────────┐
│  [Thumbnail (16:9)]│
├────────────────────┤
│ HEADLINE (18px)    │
│                    │
│ Byline | Category  │
│ [Pulse/Amber Badge]│
│ [Read: 3 min]      │
└────────────────────┘
```

**Tile States:**
- **Default:** Frosted glass surface with 35% opacity, 8px border-radius
- **Hover:** Opacity increases to 50%, glow effect activates, tile elevates slightly (2px shadow)
- **Eye-Track Focus:** Glow intensifies, slight zoom (1.05x scale), content preview fades in below
- **Selected:** Full color saturation, content panel slides in from right

### 2.3 Header Navigation

**Minimal Design Approach:**
- Fixed header, 56px height, Midnight Glass with 80% opacity backdrop filter
- Left Section: Brand logo (NEXUS wordmark + neural-link icon), smooth pulsing animation
- Center Section: Current time (HH:MM format, 12-hour), real-time global info ticker (rotates every 8 seconds through 4 statistics)
- Right Section: 
  - Global AI Verification Score (e.g., "92% Verified Today")
  - User Profile/Preferences (icon)
  - Settings/Notifications (icon)

**Information Ticker Content Rotation:**
1. "96M stories analyzed | 89% av. confidence"
2. "Global sentiment: +12% optimistic shift"
3. "Neural-link users: 340M active | 12M new today"
4. "Data latency: 340ms avg | 12ms median"

---

## 3. Content Organization & Hierarchy

### 3.1 Story Categorization System

**Primary Categories (Color-Coded):**
| Category | Accent Color | Icon | Avg. Confidence |
|----------|-------------|------|-----------------|
| Politics | Pulse Blue | ⬡ | 82% |
| Business | Kinetic Amber | ◆ | 88% |
| Climate | Bio-Green | ◎ | 91% |
| Technology | Pulse Blue | ⬡ | 85% |
| Health | Bio-Green | ◎ | 79% |
| Culture | Kinetic Amber | ◆ | 76% |
| Opinion | Kinetic Amber | ◆ | 68% |

**Story Type Flags:**

- **Verified Fact:** Pulse Blue border (left side, 4px thickness)
- **Breaking News:** Animated red pulse, pulsing at 1.5Hz frequency
- **Opinion/Commentary:** Kinetic Amber dashed border, 2px dash-gap pattern
- **Climate Impact:** Bio-Green bottom border with carbon/environmental icon
- **Data-Driven:** Monospace font accent on headline, grid background texture
- **Explainer:** Lowercase "explain" label in sans-serif italic at 12px
- **Neural-Verified:** Icon showing linked neurons (⊗) in top-left corner

### 3.2 Content Depth Layers

**Progressive Disclosure Model:**

1. **Headline + Snippet (Spoke Level):**
   - 60 characters max for headline
   - 80-100 character subheading
   - 1-2 line body preview
   - Visual thumbnail

2. **Article Preview (Initial Click/Gaze):**
   - Headline (full, 48px)
   - Hero image/video with parallax
   - Article summary (200 words)
   - 3-5 key data points highlighted
   - Source chain and AI confidence badge
   - "Expand Document" CTA at bottom

3. **Full Article View:**
   - Standard long-form layout
   - Images interspersed every 3-4 paragraphs
   - Pull-quotes highlighted with Pulse Blue left border
   - Data visualizations with interactive hover states
   - Related story callouts in right sidebar
   - Haptic feedback markers for important passages (users can toggle)

4. **Deep Dive Mode (Optional):**
   - Source code browser showing raw data sources
   - AI fact-checking annotations inline with text
   - Comment thread from neuroscientist/expert consensus layer
   - Historical context timeline
   - Data export options (JSON, CSV)

### 3.3 Metadata Verification & Source Chain Transparency

**AI Consensus Badge Design:**

```
Badge Layout:
┌─────────────────────────┐
│  AI CONSENSUS: 89%      │ ← Confidence percentage
│  ████████░ 89/100       │ ← Visual gauge
├─────────────────────────┤
│ Verified by: 42 sources │
│ Consensus model: v7.2   │
│ Last updated: 4 min ago │
└─────────────────────────┘
```

**Source Chain Visualization:**

- Interactive flowchart showing chain from original source → aggregator → NEXUS platform
- Each link in chain has:
  - Source name and credibility score (0-100)
  - Timestamp of aggregation
  - Verification method (neural-link direct, API feed, manual review)
  - Potential bias indicators (political lean, funding source)

**Deepfake Detection Indicators:**

- "Media Verified" badge if image/video passes authenticity checks
- Forensic timeline showing any edits made to media
- Side-by-side comparison with original source material
- AI confidence score for media authenticity (separate from article confidence)

---

## 4. Ad Integration Framework

### 4.1 Contextual Utility Advertising

**Core Principle:** Ads are treated as tools, not interruptions. They provide relevant, valuable information tied to the content context.

**Ad Placement Strategy:**

**Primary Locations:**
1. **Right Sidebar (3 Units):** Premium placement, tied to Core story context
2. **Contextual Callouts:** Embedded within Perspective Spokes based on topic relevance
3. **Supply-Side Partnerships:** Native integrations (Reuters data feeds, Bloomberg terminal-lite, climate indices)
4. **Exit-Intent:** Only on desktop, appears when user begins to leave article (low opacity overlay)

### 4.2 Ad Types & Specifications

**Type 1: Contextual Data Feeds (Native Integration)**

*Use Case:* Article about electric vehicles → Real-time EV stock prices, charging station locator

*Design:*
- Container: 300x250px (desktop), 320x180px (mobile)
- Header: "Related Data" label in micro-text (10px, Neural White)
- Body: Real-time data display (stock tickers, weather, indices)
- Footer: Data source link + "Powered by [Partner]" attribution
- Border: Frosted Glass surface with Pulse Blue accent (1px top border)
- Refresh Rate: Every 10 seconds

**Type 2: Utility Services**

*Use Case:* Article about recession → Financial advisor consultation booking, debt relief resources

*Design:*
- Container: 300x180px
- Call-to-Action: Clear, one-click booking/enrollment (zero-click when using eye-tracking)
- Relevance Score: Display how ad relates to article (e.g., "92% relevant" in small text)
- Safety Guardrails: User consent required for data sharing, transparent privacy policy link

**Type 3: Editorial Recommendations (Sponsored Content Mode)**

*Use Case:* Clearly marked editorial features sponsored by brands

*Design:*
- Distinct visual treatment: Kinetic Amber border (dashed), "SPONSORED" label (12px, bold)
- Functional separation: Always in designated zone (bottom of Perspective Spokes, never Core)
- Transparency: Clear disclosure of advertiser relationship
- User Control: One-click toggle to reduce/hide sponsored content

### 4.3 Programmatic Integration & Real-Time Relevance

**Content-Ad Matching Algorithm:**

```
Relevance Score = (Topic_Match × 0.4) + (Intent_Match × 0.35) + (Audience_Match × 0.25)

Topic_Match = Semantic similarity between article keywords and ad category
Intent_Match = User engagement pattern (e.g., climate readers → climate-related ads)
Audience_Match = Demographic/professional alignment (with privacy constraints)

Result: 0-100 scale
- 80-100: Primary sidebar placement
- 60-79: Contextual callout within spokes
- Below 60: No placement (suppress ad to maintain UX quality)
```

**Refresh Logic:**
- Ads update every 30-60 seconds based on content trending
- If relevance drops below 70% between updates, immediately replace
- Maximum ad refresh: 4 updates per article session (prevents user distraction)

### 4.4 Haptic & Neural-Link Ad Feedback

**Subtle Engagement Signals:**
- Gentle haptic pulse on ad appearance (if user has haptics enabled, intensity: 25%)
- Enhanced haptic on click/tap (intensity: 60%, duration: 200ms)
- Neural-link telemetry: Track whether user's attention drifts away from ad (ethical consent-based)

**Personalization (Ethical Constraints):**
- Ads adapt to user's identified profession only (e.g., "For Healthcare Professionals" label)
- Stress level detection (optional, user-controlled): Reduce ad frequency during high-cognitive-load periods
- Time-of-Day: Suppress promotional ads during late-night hours (respects sleep patterns)

---

## 5. Interaction Patterns & User Flows

### 5.1 Zero-Click Interaction Model

**Principle:** Primary actions trigger through minimal deliberate input. Eye-tracking is preferred; gesture-based and touch are fallback options.

**Interaction Hierarchy:**

| Input Method | Primary Use | Latency Target | Feedback Type |
|--------------|-------------|----------------|----------------|
| Eye Gaze (Neural-Link/Device Eye-Track) | Content focus, previews | <100ms | Glow activation, preview fade-in |
| Double-Tap or Hover (on tiles) | Article expansion | 150ms | Slide-in panel, sound effect (subtle beep) |
| Swipe Left/Right (Mobile) | Navigate between spokes | 200ms | Smooth transition, momentum physics |
| Voice Command (Neural-Link) | Category filter, search | 300ms | Confirmation audio + visual highlight |
| Haptic Pulse (Feedback) | Confirmation signal | Immediate | 60-100ms duration oscillation |

### 5.2 Eye-Tracking Interaction Details

**Gaze Targeting:**

- **Dwell Time Threshold:** 500ms of focused gaze triggers preview
- **Gaze Pointer Visualization:** Subtle crosshair (2px lines, Pulse Blue, 40% opacity) appears only when user enables it (user preference)
- **Calibration:** One-time 9-point calibration on device setup; recalibrates weekly

**Preview Expansion (On Gaze Focus):**
```
Initial State: Tile with headline + thumbnail
└─ Dwell >500ms
└─ Preview State: 
   ├─ Headline grows to 24px
   ├─ Subheading fades in
   ├─ Summary paragraph slides up from bottom
   ├─ Confidence badge becomes visible
   ├─ AI consensus ring animates
   └─ Duration: 300ms transition

Full Expansion (Eye-blink or second dwell):
└─ Side panel slides in from right
└─ Full article preview displayed
└─ CTA button highlights
```

**Cognitive Load Reduction:**
- System tracks gaze scatter (how scattered eye movement is); if high, reduce animation complexity
- If user avoids ads consistently (gaze never rests on ad units), gradually reduce their frequency
- Fatigue detection: If blink rate increases (stress indicator), tone down color intensity and reduce auto-refresh frequency

### 5.3 Gesture Interaction (Mobile & Touchscreen)

**Single Gesture Library:**

| Gesture | Action | Feedback |
|---------|--------|----------|
| Double-Tap Spoke Tile | Open article preview | Scale animation + haptic pulse |
| Swipe Right on Article | Return to homepage | Slide transition + subtle audio |
| Pinch Zoom on Data Visualization | Expand chart | Haptic pulse at start/end, zoom animation |
| Long-Press on Story | Share/Save menu | Haptic sustained pulse, context menu rises |
| Vertical Scroll (on article) | Read through content | No friction scrolling, momentum physics |
| Swipe Left (on homepage) | Next page of spokes | Carousel transition, haptic at boundaries |

**Gesture Friction Zones:**
- Swipe zones clearly defined (left/right edges are 40px wide, easier swipe targets)
- Accidental swipes prevented by drag threshold (must move >30px in direction)
- Long-press threshold: 700ms (reduced from typical 1s for neural-link users, who have lower precision tolerance)

### 5.4 Voice Interface (Neural-Link Users)

**Wake Word:** "Nexus, [command]"

**Command Examples:**

```
"Nexus, show me verified stories about climate"
→ Filters Core story and Spokes to Climate category, displays confidence badges

"Nexus, read me the top 3 stories"
→ Audio playback of headlines + summaries, neural-link audio interface

"Nexus, what did I miss in the last hour?"
→ Generates summary of trending stories, personalized to user interests

"Nexus, check this story's sources"
→ Highlights source chain visualization, speaks through source credibility scores

"Nexus, reduce cognitive load"
→ Enters "Power Reading" mode: reduced animations, larger text, simplified layouts
```

**Audio Specs:**
- Female or Male voice available (user preference)
- Speech rate: 160 WPM (words per minute) standard, adjustable 120-200 WPM
- Voice tone: Professional, calm, inflection for emphasis but not robotic

### 5.5 Haptic Feedback Design

**Haptic Library:**

| Event | Pattern | Intensity | Duration |
|-------|---------|-----------|----------|
| Ad appearance | Single pulse | 25% | 150ms |
| Story selection | Double pulse | 60% | 100ms × 2 |
| Verification update | Soft oscillation | 40% | 400ms |
| Breaking news alert | Strong burst + pulse | 80% | 200ms + 100ms |
| Scroll boundary | Subtle tap | 30% | 100ms |
| Voice command heard | Ascending pulse | 50% | 200ms |
| Error/cancellation | Negative buzz | 70% | 300ms (irregular pattern) |

**Device Compatibility:**
- Motor-based haptics (traditional) map to intensity percentages directly
- Piezo haptics (high-precision) use frequency modulation for nuance
- Fallback to audio cues if haptics unavailable

---

## 6. Technical Infrastructure & Implementation

### 6.1 Rendering Architecture: Fragmented Device-Side Rendering

**System Design Principle:** Content rendering occurs on edge devices using distributed computation, not centralized server rendering.

**Architecture Diagram:**

```
┌─────────────────────────────────────────┐
│         NEXUS Cloud (Content Hub)       │
│  - Raw content aggregation              │
│  - AI verification service              │
│  - Neural-link API endpoint              │
├─────────────────────────────────────────┤
        ↓↓↓ (Data Payload Only) ↓↓↓
┌─────────────────────────────────────────┐
│      Orbital Mesh Network (5G/6G)       │
│  - Edge compute nodes (300+ globally)   │
│  - <10ms propagation latency            │
└─────────────────────────────────────────┘
        ↓↓↓ (Rendered frames) ↓↓↓
┌──────────────────────────────────────────┐
│    User Device (Client-Side Rendering)   │
│  - GPU-accelerated layout                │
│  - Eye-tracking + haptics integration    │
│  - Local particle system (Data Nebula)   │
│  - Voice processing (local or edge)      │
└──────────────────────────────────────────┘
```

**Payload Minimization:**

Instead of sending rendered HTML/CSS from server:
1. Server sends JSON content + metadata
2. Client fetches layout templates (cached locally)
3. Client assembles layout using WebGL or native rendering
4. Verification data streams separately for real-time updates

**Example Payload Structure:**

```json
{
  "coreStory": {
    "id": "story_2050_climate_01",
    "headline": "Global Temperature Stalls: Tipping Point Averted?",
    "body": "...",
    "images": ["image_url_1", "image_url_2"],
    "aiConsensus": {
      "confidence": 89,
      "sourcesCount": 42,
      "lastUpdate": "2026-02-06T10:15:00Z"
    },
    "category": "climate",
    "metadata": {
      "readTime": 3,
      "sourceChain": [...]
    }
  },
  "perspectives": [
    { "id": "...", "headline": "...", ... },
    ...
  ]
}
```

**Payload Size Target:** <350KB for full homepage (including all story data, images referenced as URLs not base64)

### 6.2 Network Architecture: Orbital Mesh

**Network Topology:**

- **Core Layer:** 12 continental data centers (US East/West, EU, Asia-Pacific, etc.)
- **Edge Layer:** 300+ edge compute nodes distributed globally (urban centers, ISP hubs)
- **Mesh Routing:** Nodes communicate peer-to-peer; content caches locally based on regional trending
- **Latency SLA:** 
  - Content delivery: <100ms globally (p95)
  - API responses: <50ms (p95)
  - Real-time updates (verified data): <500ms (p95)

**Fallback Protocols:**
- If primary edge node fails: Auto-reroute to secondary node (automatic, <5s switch)
- If mesh network degrades: Graceful fallback to traditional CDN (content integrity maintained)
- Offline mode: Local cache persists for 24 hours; sync on reconnect

### 6.3 Real-Time Verification Pipeline

**AI Consensus Architecture:**

```
Content Published
    ↓
Pipeline Stage 1: Source Validation (0-2 seconds)
├─ Check source credibility (prior history, track record)
├─ Verify publication date & chain of custody
├─ Scan for known fake sources
    ↓
Pipeline Stage 2: Fact Extraction (2-10 seconds)  
├─ NLP extraction of factual claims
├─ Cross-reference against knowledge base
├─ Extract named entities (people, places, dates)
    ├─ Cross-check with neural-link universal registry
    ├─ Historical validation (has this source covered this person before?)
    ↓
Pipeline Stage 3: Consensus Voting (10-30 seconds)
├─ Submit claims to 30-50 verification nodes
├─ Each node votes: Verified / Disputed / Insufficient Data
├─ Calculate consensus (supermajority >66% required for "verified")
├─ Weight votes by node credibility score
    ↓
Pipeline Stage 4: Dispute Resolution (Ongoing, if consensus <70%)
├─ Flag for human expert review
├─ Schedule expert panel (if critical news)
├─ Update confidence as new data arrives
    ↓
Consumer: Displays confidence badge in real-time
└─ Triggers updates to badge every 2-3 minutes as consensus evolves
```

**Confidence Score Calculation:**

```
Confidence = (Agreement_Rate × 0.5) + (Source_Quality × 0.3) + (Historical_Accuracy × 0.2)

Agreement_Rate = (Verified_Votes / Total_Votes) when >66%
Source_Quality = Average credibility score of all sources reporting the story
Historical_Accuracy = How often this source has been accurate in past (time-decayed, recent accuracy weighted higher)

Output: 0-100 scale, updated continuously
```

**Visual Feedback:**
- Badge confidence ring animates to new percentage over 500ms
- Color shift if confidence drops (Blue → Amber → Red)
- Notification sent to user if article they read drops below 70% confidence

### 6.4 Data Nebula: Real-Time Global Mood Visualization

**Data Sources:**

| Data Stream | Update Frequency | Particle Representation |
|------------|-----------------|--------------------------|
| Global news sentiment (AI-analyzed) | Every 30 seconds | Color saturation, upward/downward drift |
| Stock market movements | Every 10 seconds | Particle speed, direction (up = green, down = red accent) |
| Social engagement metrics | Every 60 seconds | Particle density, clustering |
| Weather anomalies | Every 5 minutes | Particle color to Bio-Green intensity |
| User engagement (aggregate, privacy-preserved) | Every 2 minutes | Particle twinkle/brightness variation |

**Particle System Specs:**

```
Max Particles: 500 (adaptive down to 300 on low-end devices)
Positions: Distributed in 2000 × 1400 × 800px 3D space (behind content layer)
Velocity: 0.5-2px per frame (30-60 fps)
Lifespan: 15-30 seconds per particle
Color Transitions: Smooth interpolation over 1-2 seconds
Glow Effect: Box-shadow blur radius 20-40px, opacity follows particle color intensity
Physics: Simple gravity (0.01 acceleration downward) + orbital velocity around scene center for 30% of particles
```

**Mood Detection Algorithm:**

```
Global_Mood_Score = (Positive_Sentiment × 0.4) + (Market_Trend × 0.3) + (User_Engagement × 0.3)

Result ranges:
+100 to +50: Optimistic (Particle colors shift to Pulse Blue + Bio-Green, upward drift)
+49 to 0: Neutral (Balanced colors, orbital motion)
-1 to -50: Anxious (Kinetic Amber + Red particles, faster motion, increased density)
-51 to -100: Critical (Red dominance, chaotic particle motion, flashing intensity)
```

**Performance Optimization:**
- Particle system runs on GPU via WebGL 2.0 shaders
- Frustum culling (only render visible particles)
- Level-of-detail system (reduces particle complexity beyond z-depth)
- Render target: 60 FPS minimum; scales down to 30 FPS on constrained devices

### 6.5 Eye-Tracking Integration

**Hardware Support:**

| Platform | Hardware | API |
|----------|----------|-----|
| Neural-Link Users | Direct neural-link output | Proprietary Neuralink API |
| Desktop (Laptop/Monitor) | Infrared eye-tracker (e.g., Tobii, EyeLink) | WebGazer.js or proprietary SDK |
| Mobile (Flagship smartphones) | Built-in IR cameras (iOS/Android 14+) | MLKit Face Detection API |
| Fallback | No eye-tracking | Keyboard/mouse or touch only |

**Calibration & Privacy:**

- Calibration: 9-point target sequence (30 seconds), user-initiated
- Privacy: Gaze data never leaves device unless user explicitly consents to neural-link sync
- Consent Flow: On-boarding prompts user to enable/disable gaze tracking; can toggle per session
- Data Deletion: User can request deletion of all gaze logs (retained locally by default only)

**Gaze Event Detection:**

```
Raw Gaze Data Stream (per 16ms, 60Hz)
    ↓
Smoothing Filter: Exponential moving average (alpha=0.2)
    ↓
Fixation Detection: Gaze variance <2° for >300ms = fixation
    ↓
Saccade Detection: Gaze position changes >8° in <100ms = saccade
    ↓
Element Intersection: Map gaze coordinates to DOM elements
    ↓
Event Dispatch: 
├─ Gaze.enter (when gaze enters element)
├─ Gaze.dwell (when gaze stays >500ms)
└─ Gaze.exit (when gaze leaves element)
```

### 6.6 Haptic Feedback System

**Motor Abstraction Layer:**

```
Haptic Command (Framework-Level):
haptic.pulse(intensity: 0-100, duration: 50-500ms)

    ↓↓↓ (Translated by Device Driver)
    
Device-Specific Output:
├─ Linear Motor (vibration): Frequency modulation
├─ Rotating Motor (buzz): Variable speed
├─ Piezo Element (haptic transducer): Frequency + amplitude
└─ Bone Conduction (neural-link): Sub-audio frequency pulse
```

**Latency Target:** <50ms from event trigger to haptic perception

**Haptic Cues Library:**

Already defined in Section 5.5; implementation requires:
- Haptic engine running on separate thread (non-blocking)
- Pre-loaded haptic patterns (not generated on-the-fly)
- Pattern queuing (up to 16 queued haptic events before dropping lowest-priority)

### 6.7 Personalization Engine

**Cognitive Load Profiling:**

```
User Profile Model:
├─ Profession: Extracted from registration or neural-link data
│  └─ Maps to relevant content (e.g., "Engineer" → Tech + Science emphasis)
├─ Stress Level: Inferred from:
│  ├─ Gaze scatter (high = stressed)
│  ├─ Blink rate (elevated = stressed)
│  ├─ Session duration patterns (short bursts = busy/stressed)
│  ├─ Time-of-day (late night sessions = fatigue)
│  └─ Historical reading speed (slower = cognitively overloaded)
├─ Content Preferences: 
│  ├─ Topics engaged most frequently
│  ├─ Reading depth (% of articles read fully)
│  ├─ Interaction patterns (eye-track vs. touch preference)
│  └─ Preferred story length (short-form vs. long-form)
└─ Accessibility Needs:
   ├─ Text size preference
   ├─ Animation intensity (prefer reduced motion?)
   ├─ Color contrast (high contrast mode?)
   └─ Audio cue preferences (volume, speed)
```

**Adaptive Behavior:**

| Condition | Adaptation |
|-----------|-----------|
| High stress detected | Reduce ad frequency by 50%, extend article preview duration, dim particle animation |
| Late night (11 PM - 6 AM) | Warm color temperature boost (blue-light reduction), reduce animation frame rate to 30 FPS, suppress notifications |
| Low engagement (user skimming) | Increase headline font size by 10%, highlight key data points, auto-pause video autoplay |
| High engagement (user dwelling) | Enable full animations, expand preview content, increase ad relevance (more aggressive matching) |
| Mobile device detected | Reduce Perspective Spokes from 6 to 4 tiles, stack sidebar ads vertically, reduce particle count to 250 |

**Opt-Out Controls:**
- User can disable any aspect of personalization globally
- Per-story: "Personalize this" toggle to disable recommendations for specific articles
- Session override: Keyboard shortcut to temporarily disable adaptive behavior

### 6.8 Performance Targets

**Metrics SLA:**

| Metric | Target | Measurement |
|--------|--------|-------------|
| First Contentful Paint (FCP) | <1.2 seconds | From page request to Core story visible |
| Largest Contentful Paint (LCP) | <2.5 seconds | Hero image + core elements fully rendered |
| Cumulative Layout Shift (CLS) | <0.1 | No jank from dynamic content insertion |
| Time to Interactive (TTI) | <3 seconds | Homepage fully interactive (buttons clickable) |
| Eye-gaze response latency | <100ms | From gaze fixation to preview appearance |
| Ad load time | <150ms | Ads inserted without layout reflow |
| Data Nebula frame rate | 60 FPS | Particle system smooth at all times |
| Verification badge update | <500ms | New consensus data displayed smoothly |

**Device Support Matrix:**

| Device Class | Min Spec | Rendering Target |
|--------------|----------|------------------|
| High-End (Flagship) | Snapdragon 8-Gen 3, M3 Mac, GeForce RTX 4060 | 120 FPS, 500 particles, full animations |
| Mid-Range (Mainstream) | Snapdragon 6-Gen 1, Apple A15, RTX 3060 | 60 FPS, 350 particles, simplified animations |
| Low-End (Budget) | Snapdragon 4-Gen 1, A13 Bionic, Intel HD 630 | 30 FPS, 250 particles, opacity tricks instead of blur |
| Accessibility (Older Devices) | 5+ year old hardware | 24 FPS, 100 particles, static Data Nebula |

---

## 7. User Flows & Scenarios

### 7.1 First-Time User Onboarding

**Flow:**

```
1. Landing Page (5 seconds)
   ├─ Brief intro animation (Midnight Glass aesthetic introduction)
   ├─ Call-to-action: "Start Reading" or "Continue as Guest"
   
2. Device/Neural-Link Detection (5 seconds)
   ├─ System detects: Eye-tracker available? Haptics available? Neural-link available?
   ├─ Asks permission for each capability
   
3. Preference Setup (2 minutes, optional)
   ├─ Topics of interest (multi-select, 6 primary topics)
   ├─ Preferred interaction method (eye-gaze, touch, voice)
   ├─ Cognitive load preference (full experience vs. simplified)
   ├─ Accessibility options (text size, contrast, animation)
   
4. Calibration (if eye-tracking) (1 minute)
   ├─ 9-point calibration sequence
   ├─ Live accuracy test
   ├─ Refinement if accuracy <92%
   
5. Homepage First View
   ├─ Core story: Top trending verified story
   ├─ Perspective Spokes: Mix of user-selected topics + trending stories
   ├─ Data Nebula: Baseline state (neutral mood)
   ├─ On-screen hints: "Gaze here to preview" / "Double-tap to open"
```

**Timeline:** 8 minutes total (3 minutes if skipping optional steps)

### 7.2 Typical Reading Session (Mobile User)

**Context:** User is commuting on public transit, 12 minutes available, using phone with eye-tracking.

**Interaction Flow:**

```
0:00 - Launch app
      └─ Homepage loads (1.8s), Core story displayed
      └─ Eye-gaze focus on Core story headline
      
0:15 - Double-tap Core story
      └─ Side panel slides in with preview
      └─ Haptic pulse (confirmation)
      └─ Reads 2-paragraph summary (40 seconds)
      
0:55 - Gaze wanders to Perspective Spoke #1
      └─ Preview fade-in (gaze dwell >500ms)
      └─ Haptic pulse (gentle notification)
      
1:05 - Swipe left to see next Spokes
      └─ Carousel transition (bouncy physics)
      └─ Speaks #7-12 appear
      
2:10 - Double-tap Spoke #8 (Opinion piece)
      └─ Full article opens in modal
      └─ Kinetic Amber border indicates opinion type
      └─ Reads first 3 minutes of article
      
5:20 - Gaze on Ad #1 (Financial advising service, 85% relevant)
      └─ No haptic (ads are subtle)
      └─ User dismisses ad with swipe-down gesture
      
6:00 - New verification update arrives
      └─ Core story confidence changes 87% → 91%
      └─ Badge animates smoothly, Pulse Blue glow intensifies
      └─ Soft haptic pulse (notification, 40% intensity)
      
7:30 - Breaking news ticker notification appears
      └─ Red accent particle surge in Data Nebula (visible behind core content)
      └─ Audio alert: gentle ascending pulse
      └─ User taps notification → app scrolls to new Core story
      
10:00 - Time running low
       └─ User voice command: "Nexus, summarize what I missed"
       └─ System reads summary of 5 trending stories (2 minutes)
       └─ Neural-link interface queues them for later detailed reading
       
12:00 - User closes app
       └─ Session saved (reading progress, scroll positions)
       └─ Background sync queues new stories for offline availability
```

**Engagement Metrics for Session:**
- Stories touched: 4 (1 full read, 2 previews, 1 partial read)
- Dwell time: 12 minutes
- Scroll depth (article): 35%
- Ad interactions: 1 dismissal (low engagement)

### 7.3 Desktop Power User (Academic Researcher)

**Context:** User is a climate scientist reviewing stories for research purposes, 45 minutes available, desktop with dual monitors.

**Interaction Flow:**

```
0:00 - Launch app on primary monitor
      └─ Customized homepage: Climate + Science topics emphasized
      └─ Data Nebula shows Bio-Green particle emphasis
      
0:30 - Opens Core story about climate tech breakthroughs
      └─ Full article view on primary monitor
      └─ Source chain visualization on secondary monitor (pinned)
      
2:00 - Hovers over data chart in article
      └─ Interactive chart tooltip appears (hover-based, no click needed)
      └─ Chart expands to secondary monitor for detailed inspection
      
5:00 - User voice command: "Nexus, show me expert consensus"
      └─ System displays expert panel comments (neuroscientist-verified)
      └─ Shows 3 quotes from credentialed experts, color-coded by agreement
      
8:00 - User right-clicks on source link
      └─ Context menu: "Open source", "Export citation", "Check credibility", "Fact-check this"
      └─ Selects "Export citation" (APA format, copied to clipboard)
      
10:00 - User highlights a key passage with mouse drag
       └─ System detects highlight, shows marginal annotation UI
       └─ User adds personal note: "Confirms my hypothesis about...
       └─ Note saved to user's research library (sidebar sync)
       
15:00 - User clicks through to 4 related stories (Perspective Spokes)
        └─ Each story opens in new tab (power user behavior)
        └─ Data Nebula updates, reflecting user's engagement with climate stories
        
25:00 - User initiates "Deep Dive Mode"
        └─ Interface expands to show:
        │  ├─ Original article (primary view)
        │  ├─ AI inline fact-checking annotations (right panel)
        │  ├─ Source credibility timeline (bottom panel)
        │  └─ Related research papers (left sidebar, fetched from academic databases)
        
35:00 - User selects multiple stories for export
        └─ Right-click multi-select on tabs
        └─ "Export as research bundle" → Creates JSON with articles + metadata + verification data
        └─ Exports to local drive for offline analysis
        
45:00 - User closes app
        └─ All annotations, notes, and selections backed up to cloud
```

**Power User Features Utilized:**
- Multi-tab reading
- Deep Dive Mode
- Research note-taking
- Citation export
- Fact-checking annotations
- Research bundle compilation

---

## 8. Accessibility & Equity

### 8.1 Inclusive Design Requirements

**Visual Accessibility:**

- WCAG 2.1 AA compliance minimum (AAA for critical elements like verification badges)
- Color contrast ratio: 4.5:1 minimum for body text, 3:1 for large text
- Alternative color coding: Use not just color but also icons/patterns to identify story types
- Font size: Minimum 14px for body, accessible zoom up to 200% without horizontal scroll loss
- Dark mode default with optional light mode (reduced eye strain, especially for late-night reading)

**Cognitive Accessibility:**

- Reading time estimates on all stories (e.g., "4 min read")
- Option to simplify layout: Hide ads, reduce particle effects, increase text spacing
- Clear labeling: Every interactive element must have descriptive text, not just icons
- Consistent navigation: Confirm new users know where primary controls are located
- Content chunking: Long articles broken into scannable sections with subheadings every 2-3 paragraphs

**Motor Accessibility:**

- Keyboard-only interface: All functionality accessible via Tab, Enter, Arrow keys
- Touch targets: Minimum 44×44px for interactive elements (mobile), 30×30px for desktop
- Reduced dexterity: Multi-tap gestures have single-tap alternatives
- Voice control: Complete UI navigation via voice commands (no menu buried more than 2 levels deep)

**Hearing Accessibility:**

- Captions: All video content includes auto-generated captions (edge-side processing)
- Audio descriptions: Option to enable for key visuals in stories
- Visual feedback: For all audio cues, provide on-screen visual equivalent (haptic + visual pulse)
- No critical information conveyed through sound alone

**Neural-Link Accessibility:**

- Non-neural users: Full feature parity without neural-link (using eye-tracker or traditional input)
- Neural-link opt-in: Users can gradually adopt neural-link features; no features locked behind it
- Graceful degradation: If neural-link disconnects mid-session, app reverts to fallback input smoothly

### 8.2 Equity in Ad Targeting & Personalization

**Ethical Guardrails:**

- No discriminatory targeting (no ads excluded based on race, ethnicity, national origin, sexual orientation)
- Profession-based targeting permissible (e.g., "For Healthcare Professionals") only with user consent
- Stress-level targeting: Can reduce ad frequency during high stress, but cannot increase predatory offers during stress
- Avoid dark patterns: No ads designed to exploit user fatigue or time-pressure

**Transparency Requirements:**

- "Why this ad?" link on every ad unit, explaining matching criteria
- User can opt out of any targeting criterion (stress level adaptation, profession targeting, etc.)
- Monthly privacy report: "This month, you were targeted for X ads based on Y data points"
- Ad-free reading: Option to pay subscription fee for completely ad-free experience ($9.99/month)

---

## 9. Launch Phasing & Rollout

### 9.1 Phase 1: Beta (Months 1-3)

**Scope:** Limited deployment to 50,000 early adopters (neural-link users prioritized)

**Features:**
- Core + Perspective Spokes layout
- Basic AI verification (confidence badges)
- Eye-tracking integration (neural-link only)
- Mobile and desktop versions

**Exclusions:**
- Voice interface (still in training)
- Deep Dive Mode
- Full Data Nebula system
- Personalization engine
- Ad system (replaced with placeholder content)

**Metrics to Track:**
- Engagement time per session
- Feature usage (which spokes clicked most, eye-tracking dwell times)
- Performance metrics (FCP, LCP, TTI)
- User satisfaction (NPS survey, exit surveys)
- Crash reports and errors

### 9.2 Phase 2: Soft Launch (Months 4-6)

**Scope:** Expand to 500,000 users; availability in English-speaking countries

**New Features:**
- Voice interface (beta)
- Haptic feedback system
- Data Nebula background (limited particle count)
- Ads (contextual data feeds and utility services only)
- Ad-free subscription tier

**Metrics:**
- Ad CTR (click-through rate) and engagement
- Voice command accuracy and user satisfaction
- Haptic feedback effectiveness (user surveys)
- Subscription conversion rate
- Content discovery metrics (which Spokes users discover independently)

### 9.3 Phase 3: Full Launch (Month 7+)

**Scope:** Global rollout; all features enabled

**New Features:**
- Full Data Nebula mood detection
- Deep Dive Mode
- Full personalization engine
- Expert panel comments (neuroscientist-verified)
- Multi-language support (Phase 3.2, Months 8-10)
- Integration with external research databases (for power users)

**Go/No-Go Criteria:**
- Verification accuracy >85% (measured by expert review of sample stories)
- System uptime 99.5%+ (measured over 30 days)
- User satisfaction (NPS) >50
- Performance metrics all meet targets (FCP <1.2s, LCP <2.5s, etc.)
- Zero critical security vulnerabilities

---

## 10. Success Metrics & KPIs

### 10.1 Engagement Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| Daily Active Users (DAU) | 50M+ by Year 2 | App opens per day |
| Monthly Active Users (MAU) | 200M+ by Year 2 | Unique users per month |
| Average Session Length | 18 minutes | Time from app open to close |
| Stories Per Session | 4-6 | Number of stories touched (preview or full-read) |
| Subscription Conversion | 8-12% | Ad-free subscribers as % of engaged users |
| Return Rate (7-day) | 60%+ | Users returning within 7 days |
| Feature Adoption (Eye-Track) | 70% of Users | % of capable users who enable eye-tracking |

### 10.2 Content Quality Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| Verification Accuracy | 92%+ | Measured by expert panel spot-checks |
| Avg. Story Confidence | 82%+ | Mean AI confidence across all stories |
| Deepfake Detection Rate | 99%+ | % of manipulated media correctly flagged |
| Source Diversity | 200+ sources avg. per story | Unique sources per story |
| Expert Consensus Participation | 10K+ experts | Active expert reviewers in system |

### 10.3 Technical Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| Platform Uptime | 99.9% | Monthly availability |
| Latency (p95) | <100ms globally | Content delivery latency |
| First Contentful Paint | <1.2s | Median load time |
| Crash Rate | <0.5% | App crashes per 1,000 sessions |
| Data Privacy Incidents | Zero | Number of unauthorized data access events per year |

### 10.4 Business Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| Ad CPM (Cost Per 1K impressions) | $12-18 | Revenue per thousand ad impressions |
| Ad CTR (Click-through Rate) | 3-5% | Clicks per ad impression |
| Subscription ARPU | $8-12/month | Average revenue per user (subscribers) |
| Gross Margin | 55%+ | (Revenue - COGS) / Revenue |
| Customer Acquisition Cost (CAC) | <$2 | Cost to acquire one user |

---

## 11. Risk Mitigation & Contingencies

### 11.1 Technical Risks

| Risk | Severity | Mitigation |
|------|----------|-----------|
| Mesh network fails | Critical | Fallback CDN ready, manual activation <5 min |
| Verification accuracy drops | High | Human expert review queue, pause auto-badge updates |
| Eye-tracking calibration issues | Medium | Multi-device support (fallback to touch), recalibration workflow |
| Particle system performance on low-end devices | Medium | Graceful degradation (static nebula, reduced particles) |
| Neural-link API instability | High | Local fallback mode, offline content cache, notification system |

### 11.2 Content & Moderation Risks

| Risk | Severity | Mitigation |
|------|----------|-----------|
| Misinformation slips through verification | Critical | Expert appeal process, rapid human review, content retraction protocol |
| Deepfake not detected | High | Multi-model ensemble (3+ independent deepfake detectors), flag borderline cases |
| Political manipulation/astroturfing | High | Anomaly detection (unusual surge patterns), source credibility auditing |
| Copyright violations in story images | Medium | Automated rights checking pre-display, DMCA takedown workflow |

### 11.3 Privacy & Security Risks

| Risk | Severity | Mitigation |
|------|----------|-----------|
| Gaze tracking data breach | Critical | Encryption at rest, no centralized gaze storage without explicit consent |
| Neural-link credentials compromised | Critical | Multi-factor auth, hardware security keys, regular penetration testing |
| Ad network data leak | High | Third-party ad vendor audits, data minimization (no PII shared) |
| User personalization profile misuse | High | Strong consent controls, annual user audit rights, purpose limitation |

---

## Appendix A: Technical Specifications

### A.1 API Specifications

**Base URL:** `https://api.nexus.news/v2`

**Authentication:** OAuth 2.0 with JWT tokens, neural-link hardware keys optional

**Core Endpoints:**

```
GET /homepage
  Returns: Core story + 6 Perspective Spokes
  Query params: ?timezone=UTC&lang=en-US
  Response: ~350KB JSON
  
GET /verification/{story_id}
  Returns: AI consensus data, confidence timeline, source chain
  Response: ~45KB JSON
  
GET /stream/breaking-news
  Returns: Server-Sent Events stream of breaking news
  Payload: New stories as they're verified
  
POST /personalization/profile
  Updates: User preferences, cognitive load state
  Params: {profession, topics, stressLevel}
  
GET /deep-dive/{story_id}
  Returns: Full article + annotations + expert comments + source details
  Response: ~500KB JSON
```

### A.2 Data Models

**StoryObject:**
```json
{
  "id": "story_uuid",
  "headline": "string",
  "subheadline": "string",
  "body": "string",
  "images": ["url1", "url2"],
  "category": "enum[politics, business, climate, technology, health, culture, opinion]",
  "aiConsensus": {
    "confidence": 0-100,
    "sourceCount": int,
    "lastUpdate": "ISO8601",
    "votes": { "verified": int, "disputed": int, "inconclusive": int }
  },
  "metadata": {
    "readTime": int,
    "publishedAt": "ISO8601",
    "updatedAt": "ISO8601",
    "sourceChain": [...],
    "mediaAuthenticity": 0-100
  }
}
```

---

## Appendix B: Design Assets & Resources

**Color Palettes (CSS Variables):**
```css
:root {
  --midnight-base: #0A0E27;
  --frosted-glass: #1A1F3A;
  --deep-void: #000000;
  --pulse-blue: #00D9FF;
  --kinetic-amber: #FFB800;
  --bio-green: #00FF88;
  --neural-white: #F0F0F5;
  --error-red: #FF4444;
}
```

**Typography Stack:**
```css
--headline-font: "Orbitron", "IBM Plex Mono", monospace;
--body-font: "Inter", "Roboto", -apple-system, sans-serif;
--code-font: "Courier Prime", "Courier New", monospace;
```

**Breakpoints (Responsive Design):**
```
Mobile: 0-767px
Tablet: 768-1024px
Desktop: 1025-1920px
Ultra-wide: 1921px+
```

---

## Appendix C: Glossary

- **AI Consensus:** Verification system where 30-50 AI nodes vote on story accuracy
- **Data Nebula:** Real-time particle background reflecting global news sentiment
- **Deep Dive Mode:** Advanced view showing raw sources, annotations, and expert comments
- **Eye-Tracking:** Input method using user's eye position to navigate UI
- **Frosted Glass:** Semi-transparent UI elements with blur effect (glassmorphism)
- **Kinetic Amber:** Neon orange accent color for opinions and commentary
- **Mesh Network:** Distributed edge computing nodes delivering content globally
- **Neural-Link:** Direct brain-computer interface (Neuralink or similar technology)
- **Perspective Spokes:** Secondary stories orbiting the main Core story
- **Pulse Blue:** Neon cyan accent color for verified facts
- **Source Chain:** Transparent display of information's path from origin to user
- **Zero-Click Interface:** UI requiring minimal deliberate interaction (gaze, hover, voice)

---

## Document Control

**Version History:**

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | Feb 6, 2026 | Design Team | Initial specification |
| 1.1 | [Pending] | [TBD] | [Post-launch updates] |

**Next Review:** Month 1 of beta phase

**Stakeholders:** Design Team, Engineering Team, Product Management, Legal (content moderation), Security Team

---

**End of Design Specification**

