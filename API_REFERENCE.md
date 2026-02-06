# NEXUS 2050 - API Reference

Base URL: `http://localhost:3001/api`

---

## 📍 Endpoints

### 1. GET `/homepage`

**Description:** Returns the homepage content with core story, perspective spokes, and global mood data.

**Query Parameters:**
- `timezone` (optional): User's timezone (e.g., `UTC`, `America/New_York`)
- `lang` (optional): Language code (e.g., `en-US`, `es-MX`)

**Response:**
```json
{
  "coreStory": {
    "id": "uuid",
    "headline": "Global Temperature Stalls: Tipping Point Averted?",
    "subheadline": "Latest developments in 2050 news landscape",
    "body": "New research suggests global climate...",
    "category": "climate",
    "images": ["https://..."],
    "type": "core",
    "publishedAt": "2026-02-06T10:15:00Z",
    "readTime": 5,
    "sourceCount": 42,
    "mediaAuthenticity": 92,
    "aiConsensus": {
      "storyId": "uuid",
      "confidence": 89,
      "sourceCount": 42,
      "votes": {
        "verified": 31,
        "disputed": 6,
        "inconclusive": 5
      },
      "lastUpdate": "2026-02-06T10:16:00Z",
      "sources": [
        {
          "id": "uuid",
          "name": "Source 1",
          "credibility": 85,
          "timestamp": "2026-02-06T09:45:00Z",
          "verificationMethod": "neural-link-direct"
        }
      ]
    }
  },
  "perspectiveSpokes": [
    {
      "id": "uuid",
      "headline": "AI Consensus Verification Prevents Mass Misinformation",
      "subheadline": "New verification methods...",
      "category": "technology",
      "images": ["https://..."],
      "publishedAt": "2026-02-06T09:30:00Z",
      "readTime": 3,
      "aiConsensus": { ... }
    }
    // ... 5 more spokes
  ],
  "nebula": {
    "mood": "neutral",
    "moodScore": 0,
    "timestamp": "2026-02-06T10:16:00Z"
  }
}
```

**Example Request:**
```bash
curl "http://localhost:3001/api/homepage?timezone=UTC"
```

---

### 2. GET `/story/:id`

**Description:** Returns full article with deep-dive data, expert comments, and related stories.

**Parameters:**
- `id` (required): Story UUID

**Response:**
```json
{
  "id": "uuid",
  "headline": "Global Temperature Stalls: Tipping Point Averted?",
  "body": "Full article body text...",
  "category": "climate",
  "images": ["https://..."],
  "publishedAt": "2026-02-06T10:15:00Z",
  "readTime": 5,
  "aiConsensus": { ... },
  "expertComments": [
    {
      "expert": "Dr. Sarah Chen",
      "role": "Climate Scientist",
      "consensus": "verified",
      "comment": "The data aligns with our models."
    },
    {
      "expert": "Prof. James Mitchell",
      "role": "Journalist",
      "consensus": "verified",
      "comment": "Multiple independent sources confirm."
    }
  ],
  "relatedStories": [
    { "id": "uuid", "headline": "...", ... }
  ]
}
```

**Example Request:**
```bash
curl "http://localhost:3001/api/story/abc123-def456"
```

---

### 3. POST `/verification/:storyId`

**Description:** Updates AI verification consensus data for a story.

**Parameters:**
- `storyId` (required): Story UUID

**Request Body:**
```json
{
  "confidence": 92,
  "votes": {
    "verified": 35,
    "disputed": 4,
    "inconclusive": 2
  }
}
```

**Response:**
```json
{
  "success": true,
  "verification": {
    "storyId": "uuid",
    "confidence": 92,
    "sourceCount": 41,
    "votes": { ... },
    "lastUpdate": "2026-02-06T10:20:00Z",
    "sources": [ ... ]
  }
}
```

**Example Request:**
```bash
curl -X POST "http://localhost:3001/api/verification/abc123-def456" \
  -H "Content-Type: application/json" \
  -d '{"confidence": 92, "votes": {"verified": 35, "disputed": 4, "inconclusive": 2}}'
```

---

### 4. GET `/stream/breaking-news` (Server-Sent Events)

**Description:** Real-time stream of breaking news updates. Uses Server-Sent Events (SSE).

**Response Format:**
```
data: {"id":"uuid","headline":"Breaking News...","timestamp":"2026-02-06T10:25:00Z","confidence":95}

data: {"id":"uuid","headline":"Another Breaking...","timestamp":"2026-02-06T10:26:00Z","confidence":88}
```

**Example Request (JavaScript):**
```javascript
const eventSource = new EventSource('http://localhost:3001/api/stream/breaking-news');

eventSource.onmessage = (event) => {
  const story = JSON.parse(event.data);
  console.log('Breaking news:', story);
};

eventSource.onerror = () => {
  eventSource.close();
};
```

**Closing the connection:**
```javascript
eventSource.close();
```

---

### 5. POST `/personalization/profile`

**Description:** Stores user preferences for personalization and content adaptation.

**Request Body:**
```json
{
  "profession": "Healthcare Professional",
  "topics": ["health", "climate", "technology"],
  "stressLevel": 45
}
```

**Response:**
```json
{
  "success": true,
  "profile": {
    "profession": "Healthcare Professional",
    "topics": ["health", "climate", "technology"],
    "stressLevel": 45,
    "updatedAt": "2026-02-06T10:30:00Z",
    "id": "uuid"
  }
}
```

**Example Request:**
```bash
curl -X POST "http://localhost:3001/api/personalization/profile" \
  -H "Content-Type: application/json" \
  -d '{
    "profession": "Engineer",
    "topics": ["technology", "climate"],
    "stressLevel": 35
  }'
```

---

### 6. GET `/health`

**Description:** System health check endpoint. Returns server status and metrics.

**Response:**
```json
{
  "status": "healthy",
  "uptime": 3456.78,
  "timestamp": "2026-02-06T10:35:00Z",
  "stories": 7
}
```

**Example Request:**
```bash
curl http://localhost:3001/api/health
```

---

## 🔄 Data Models

### Story Object

```typescript
interface Story {
  id: string;                    // UUID
  headline: string;              // Max 60 chars recommended
  subheadline: string;          // Max 100 chars
  body: string;                 // Full article text
  category: CategoryType;       // politics | business | climate | etc.
  images: string[];             // Image URLs
  type?: 'core' | 'spoke';     // Story position
  publishedAt: ISO8601String;  // Publication timestamp
  readTime: number;             // Minutes
  sourceCount: number;          // Number of sources
  mediaAuthenticity: number;    // 0-100%
}
```

### Verification Object

```typescript
interface Verification {
  storyId: string;
  confidence: number;             // 0-100%
  sourceCount: number;
  votes: {
    verified: number;
    disputed: number;
    inconclusive: number;
  };
  lastUpdate: ISO8601String;
  sources: Source[];
}

interface Source {
  id: string;
  name: string;
  credibility: number;            // 0-100%
  timestamp: ISO8601String;
  verificationMethod: 'neural-link-direct' | 'api-feed' | 'manual-review';
}
```

### AIConsensus Object

```typescript
interface AIConsensus extends Verification {
  // Contains all Verification fields
}
```

---

## 📊 Status Codes

| Code | Meaning | Example |
|------|---------|---------|
| 200 | Success | Story data returned |
| 400 | Bad Request | Invalid parameters |
| 404 | Not Found | Story ID doesn't exist |
| 500 | Server Error | Database connection failed |
| 503 | Service Unavailable | Server overloaded |

---

## ⏱️ Rate Limiting

- No rate limiting in development
- Production: 100 requests/minute per IP
- SSE (breaking news): 1 connection per client

---

## 🔐 Authentication

Currently not required. Production implementation should add:

```bash
# Bearer token in Authorization header
curl "http://localhost:3001/api/homepage" \
  -H "Authorization: Bearer your_token_here"
```

---

## 💾 Caching Strategy

### Client-side (Browser)
- Homepage: Cache for 5 minutes
- Stories: Cache for 10 minutes
- Verification: Cache for 2 minutes
- SSE: No cache (real-time)

### Server-side
- Mock data regenerated on each request (development)
- Production: Implement Redis for backend caching

---

## 🔗 Integration Examples

### Fetch Homepage with Error Handling
```javascript
async function loadHomepage() {
  try {
    const response = await fetch('/api/homepage');
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    const data = await response.json();
    console.log('Homepage loaded:', data);
    return data;
  } catch (error) {
    console.error('Failed to load homepage:', error);
    // Show fallback UI
  }
}
```

### Listen to Breaking News
```javascript
function subscribeToBreakingNews() {
  const es = new EventSource('/api/stream/breaking-news');
  
  es.onmessage = (event) => {
    const story = JSON.parse(event.data);
    showNotification(`Breaking: ${story.headline}`);
    // Update UI with new story
  };
  
  es.onerror = () => {
    console.error('Connection lost, attempting reconnect...');
    es.close();
    setTimeout(subscribeToBreakingNews, 5000);
  };
}

subscribeToBreakingNews();
```

### Update User Preferences
```javascript
async function savePreferences(profession, topics) {
  const response = await fetch('/api/personalization/profile', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ profession, topics, stressLevel: 50 })
  });
  
  const result = await response.json();
  if (result.success) {
    console.log('Preferences saved:', result.profile);
  }
}
```

---

## 🚀 Next Steps

- Implement authentication (JWT)
- Add database (PostgreSQL/MongoDB)
- Implement actual AI verification pipeline
- Add API logging and monitoring
- Rate limiting middleware
- Request validation with Joi/Yup

---

**API Documentation v1.0**  
Last Updated: February 6, 2026
