# NEXUS 2050 - Deployment Guide

This guide covers deploying the NEXUS platform to production environments.

## 📋 Pre-Deployment Checklist

- [ ] All tests pass: `npm run build` succeeds
- [ ] Environment variables configured: `.env` set for production
- [ ] API endpoints verified: `npm run preview` loads without errors
- [ ] No console errors in DevTools
- [ ] Performance targets met (see README.md)
- [ ] All images optimized
- [ ] HTTPS enabled on production domain

---

## 🚀 Deployment Options

### Option 1: Vercel (Recommended - Free)

**Advantages:** Free tier, automatic HTTPS, global CDN, easy deployment

1. **Create Vercel account:**
   - Go to [vercel.com](https://vercel.com)
   - Sign up with GitHub/GitLab/email

2. **Push code to Git:**
   ```bash
   git init
   git add .
   git commit -m "Initial NEXUS 2050 platform"
   git push origin main
   ```

3. **Import project to Vercel:**
   - Click "New Project"
   - Select your repository
   - Configure:
     - Framework: Other
     - Build Command: `npm run build`
     - Output Directory: `dist`

4. **Set environment variables:**
   - Settings → Environment Variables
   - Add: `PORT=3001`
   - Add: `NODE_ENV=production`

5. **Deploy:**
   - Click "Deploy"
   - Your app is live at `your-project.vercel.app`

### Option 2: Netlify

1. **Connect Git repository to Netlify**
2. **Build Settings:**
   - Build command: `npm run build`
   - Publish directory: `dist`
3. **Deploy manually:**
   ```bash
   npm install -g netlify-cli
   netlify deploy --prod
   ```

### Option 3: Docker + Cloud Run (Google Cloud)

**Dockerfile:**
```dockerfile
FROM node:18-alpine

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Build frontend
COPY . .
RUN npm run build

# Start backend server
EXPOSE 3001
CMD ["npm", "start"]
```

**Deploy:**
```bash
# Build and push Docker image
docker build -t nexus-2050 .
docker tag nexus-2050 gcr.io/YOUR-PROJECT-ID/nexus-2050
docker push gcr.io/YOUR-PROJECT-ID/nexus-2050

# Deploy to Cloud Run
gcloud run deploy nexus-2050 \
  --image gcr.io/YOUR-PROJECT-ID/nexus-2050 \
  --platform managed \
  --region us-central1 \
  --port 3001
```

### Option 4: Traditional VPS (AWS EC2, DigitalOcean, Linode)

1. **SSH into server:**
   ```bash
   ssh user@your-server-ip
   ```

2. **Install Node.js:**
   ```bash
   curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
   sudo apt install -y nodejs
   ```

3. **Clone repository:**
   ```bash
   git clone https://github.com/your-username/nexus-2050.git
   cd nexus-2050
   ```

4. **Install dependencies:**
   ```bash
   npm ci --only=production
   npm run build
   ```

5. **Set up PM2 process manager:**
   ```bash
   npm install -g pm2
   pm2 start server/index.js --name "nexus-api"
   pm2 save
   pm2 startup
   ```

6. **Set up Nginx reverse proxy:**
   ```bash
   sudo apt install -y nginx
   ```

   **Create `/etc/nginx/sites-available/nexus`:**
   ```nginx
   server {
     listen 80;
     server_name your-domain.com;

     location / {
       proxy_pass http://localhost:3001;
       proxy_http_version 1.1;
       proxy_set_header Upgrade $http_upgrade;
       proxy_set_header Connection 'upgrade';
       proxy_set_header Host $host;
       proxy_cache_bypass $http_upgrade;
     }
   }
   ```

   **Enable site:**
   ```bash
   sudo ln -s /etc/nginx/sites-available/nexus /etc/nginx/sites-enabled/
   sudo nginx -t
   sudo systemctl restart nginx
   ```

7. **Set up SSL with Let's Encrypt:**
   ```bash
   sudo apt install -y certbot python3-certbot-nginx
   sudo certbot certonly --nginx -d your-domain.com
   ```

---

## 🔒 Security Configuration

### Environment Variables (.env.production)
```env
PORT=3001
NODE_ENV=production
VITE_API_URL=https://your-domain.com/api
CORS_ORIGIN=https://your-domain.com
```

### CORS Headers (server/index.js)
```javascript
const corsOptions = {
  origin: process.env.CORS_ORIGIN || 'https://your-domain.com',
  credentials: true,
  optionsSuccessStatus: 200
};
app.use(cors(corsOptions));
```

### Security Headers
Add to Express server:
```javascript
app.use((req, res, next) => {
  res.header('X-Content-Type-Options', 'nosniff');
  res.header('X-Frame-Options', 'DENY');
  res.header('X-XSS-Protection', '1; mode=block');
  res.header('Referrer-Policy', 'strict-origin-when-cross-origin');
  next();
});
```

### HTTPS/SSL
- Always use HTTPS in production
- Redirect HTTP → HTTPS:
```javascript
app.use((req, res, next) => {
  if (req.header('x-forwarded-proto') !== 'https') {
    res.redirect(`https://${req.header('host')}${req.url}`);
  } else {
    next();
  }
});
```

---

## 📊 Performance Optimization

### Frontend (Vite build)
```javascript
// vite.config.js
export default {
  build: {
    minify: 'terser',
    sourcemap: false,
    rollupOptions: {
      output: {
        manualChunks: {
          'vendor': ['react', 'react-dom'],
          'utils': ['zustand', 'date-fns']
        }
      }
    }
  }
}
```

### CDN Setup (CloudFlare - Free)
1. Add your domain to CloudFlare
2. Update nameservers at domain registrar
3. Enable "Cache Everything" rule
4. Set browser cache TTL to 1 month
5. Enable Gzip compression

### Caching Strategy
```javascript
// Cache static assets for 1 year
app.use(express.static('dist', {
  maxAge: '1y',
  etag: false
}));

// Cache API responses (2 minutes)
app.use((req, res, next) => {
  if (req.method === 'GET' && req.path.startsWith('/api')) {
    res.set('Cache-Control', 'public, max-age=120');
  }
  next();
});
```

---

## 📈 Monitoring & Logging

### Application Monitoring
Install monitoring service:
```bash
npm install --save-dev newrelic
```

### Log Management
```javascript
const fs = require('fs');
const logStream = fs.createWriteStream('app.log', { flags: 'a' });

app.use((req, res, next) => {
  console.log(`${new Date().toISOString()} ${req.method} ${req.path}`);
  logStream.write(`${new Date().toISOString()} ${req.method} ${req.path}\n`);
  next();
});
```

---

## 🔄 CI/CD Pipeline (GitHub Actions)

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy to Vercel

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Deploy to Vercel
        uses: amondnet/vercel-action@v20
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.ORG_ID}}
          vercel-project-id: ${{ secrets.PROJECT_ID}}
          working-directory: ./
          scope: your-username
```

---

## ✅ Post-Deployment

### Verify Health
```bash
curl https://your-domain.com/api/health
```

Expected response:
```json
{
  "status": "healthy",
  "uptime": 123.45,
  "timestamp": "2026-02-06T10:00:00Z",
  "stories": 7
}
```

### Test Production Build
1. Visit: `https://your-domain.com`
2. Check DevTools Console (no errors)
3. Check Network tab (all requests successful)
4. Test article click functionality

### Monitor Performance
- Google Analytics
- Lighthouse Performance
- New Relic / Datadog APM
- CloudFlare Analytics

---

## 🆘 Troubleshooting

### "Internal Server Error"
```bash
# Check server logs
pm2 logs nexus-api

# Check recent changes
git log --oneline -5

# Restart server
pm2 restart nexus-api
```

### "CORS Error"
- Verify `CORS_ORIGIN` environment variable
- Check if frontend and backend domains are configured
- Clear browser cache and retry

### "API timeout"
- Check database connectivity
- Check server resource usage (CPU, memory)
- Increase timeout value in config/api.js

### "SSL Certificate Error"
```bash
# Renew certificate
sudo certbot renew

# Check certificate expiration
openssl x509 -in /etc/letsencrypt/live/your-domain/cert.pem -noout -dates
```

---

## 📞 Support

For deployment questions, reference:
- [Vercel Docs](https://vercel.com/docs)
- [Netlify Docs](https://docs.netlify.com)
- [Docker Docs](https://docs.docker.com)
- [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices)

---

**Deployment complete! 🚀**
