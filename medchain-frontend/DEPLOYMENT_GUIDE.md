# 🚀 Medchain Frontend - Deployment Guide

Panduan lengkap untuk deployment dan testing aplikasi frontend Medchain.

## 📋 Prerequisites

- ✅ Fabric network sudah berjalan (Langkah 1-2)
- ✅ REST API server sudah berjalan (Langkah 3)
- ✅ Web browser modern (Chrome, Firefox, Safari, Edge)
- ✅ Optional: Node.js + npm (untuk development server)

## 🏃 Quick Start (Development)

### 1. Direct Browser Opening

Cara paling sederhana - buka file langsung di browser:

```bash
# Windows
start index.html

# macOS
open index.html

# Linux
xdg-open index.html
```

Atau drag-and-drop file `index.html` ke browser.

### 2. VS Code Live Server (Recommended)

1. Install extension "Live Server" di VS Code
2. Klik kanan pada `index.html`
3. Pilih "Open with Live Server"
4. Browser otomatis membuka di `http://127.0.0.1:5500`

### 3. Python Simple HTTP Server

Jika Python sudah terinstall:

```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

Akses di `http://localhost:8000/index.html`

### 4. Node.js HTTP Server

```bash
# Install http-server (optional)
npm install -g http-server

# Run server
http-server

# Server berjalan di http://127.0.0.1:8080
```

## ✅ Testing Checklist

### Before Opening Frontend

- [ ] Docker containers running:
  ```bash
  docker ps | grep -E "orderer|peer|couchdb"
  ```
  
- [ ] Fabric network healthy:
  ```bash
  docker logs orderer.example.com | tail -20
  ```

- [ ] REST API running:
  ```bash
  curl http://localhost:3000/api/health
  ```

### After Opening Frontend

1. **Dashboard Loads**
   - [ ] Statistics cards visible
   - [ ] Navigation menu works
   - [ ] Quick actions buttons present

2. **API Connection**
   - [ ] Go to Settings section
   - [ ] API Host: `http://localhost`
   - [ ] API Port: `3000`
   - [ ] Click "Test Connection" → Success message

3. **Product Operations**
   - [ ] Add New Product (modal opens)
   - [ ] Fill form fields
   - [ ] Submit → Check blockchain
   - [ ] Product appears in table

4. **Query Operations**
   - [ ] Query Product (modal opens)
   - [ ] Enter product ID
   - [ ] Submit → Display product details
   - [ ] Verify data matches blockchain

5. **Transfer Operations**
   - [ ] Transfer Product (modal opens)
   - [ ] Select organization
   - [ ] Submit → Transaction recorded
   - [ ] Check transaction history

6. **Refresh & Auto-update**
   - [ ] Click "Refresh Status" button
   - [ ] Dashboard updates
   - [ ] Auto-refresh every 30 seconds

## 🌐 Deployment Options

### Option 1: Static File Server (Recommended)

**Nginx Configuration:**

```nginx
server {
    listen 80;
    server_name medchain.example.com;

    root /var/www/medchain-frontend;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    # Cache static assets
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

**Apache Configuration:**

```apache
<VirtualHost *:80>
    ServerName medchain.example.com
    DocumentRoot /var/www/medchain-frontend

    <Directory /var/www/medchain-frontend>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    <IfModule mod_rewrite.c>
        RewriteEngine On
        RewriteBase /
        RewriteRule ^index\.html$ - [L]
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteCond %{REQUEST_FILENAME} !-d
        RewriteRule . /index.html [L]
    </IfModule>
</VirtualHost>
```

### Option 2: Node.js Express Server

**server.js:**

```javascript
const express = require('express');
const path = require('path');
const app = express();

const PORT = process.env.PORT || 3000;

// Serve static files
app.use(express.static(path.join(__dirname)));

// SPA fallback
app.get('*', (req, res) => {
    res.sendFile(path.join(__dirname, 'index.html'));
});

app.listen(PORT, () => {
    console.log(`Medchain Frontend running on http://localhost:${PORT}`);
});
```

Run:
```bash
node server.js
```

### Option 3: Docker Container

**Dockerfile:**

```dockerfile
FROM nginx:alpine
COPY . /usr/share/nginx/html
COPY default.conf /etc/nginx/conf.d/

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

**Build & Run:**

```bash
docker build -t medchain-frontend .
docker run -p 80:80 medchain-frontend
```

### Option 4: Docker Compose Integration

**docker-compose.yml:**

```yaml
version: '3.8'

services:
  frontend:
    build: ./medchain-frontend
    ports:
      - "80:80"
    environment:
      API_HOST: http://api
      API_PORT: 3000
    depends_on:
      - api

  api:
    build: ./medchain-api
    ports:
      - "3000:3000"
    environment:
      FABRIC_NETWORK_NAME: medchannel
    depends_on:
      - orderer.example.com
      - peer0.pharma.example.com

  # Other services...
```

## 🔧 Configuration

### API Connection

Frontend menggunakan LocalStorage untuk menyimpan konfigurasi API:

```javascript
// Simpan
localStorage.setItem('apiHost', 'http://localhost');
localStorage.setItem('apiPort', '3000');

// Load
const host = localStorage.getItem('apiHost');
const port = localStorage.getItem('apiPort');
```

### Update API Endpoint

Edit di **Settings** section atau langsung di DevTools:

```javascript
// Browser Console
localStorage.setItem('apiHost', 'http://api.example.com');
localStorage.setItem('apiPort', '3000');
location.reload();
```

## 🐛 Troubleshooting

### Issue: "Failed to load dashboard data"

**Solution:**
1. Check API server running: `curl http://localhost:3000/api/health`
2. Verify API configuration in Settings
3. Check browser console for errors (F12)
4. Check CORS headers in API response

### Issue: "Connection refused" error

**Solution:**
1. Verify REST API server is running
2. Check API host and port in Settings
3. Verify firewall settings
4. Check API logs for errors

### Issue: "No products displayed"

**Solution:**
1. Add products via "Add New Product" button
2. Check chaincode is deployed
3. Verify peer is connected to channel
4. Check ledger data with CLI

### Issue: "Transfer fails"

**Solution:**
1. Verify product exists in ledger
2. Check quantity is available
3. Verify transfer destination organization exists
4. Check peer has appropriate permissions

### Issue: CORS Errors

**Solution - Add CORS headers in API (app.js):**

```javascript
const cors = require('cors');
app.use(cors({
    origin: 'http://localhost:8000',
    credentials: true
}));
```

## 📊 Performance Optimization

### 1. Enable Caching

```javascript
// Cache API responses
const cache = new Map();

async function cachedFetch(key, fn, ttl = 60000) {
    if (cache.has(key)) return cache.get(key);
    const data = await fn();
    cache.set(key, data);
    setTimeout(() => cache.delete(key), ttl);
    return data;
}
```

### 2. Lazy Loading

```javascript
// Load sections on demand
document.querySelectorAll('[data-lazy]').forEach(el => {
    const observer = new IntersectionObserver(entries => {
        if (entries[0].isIntersecting) {
            loadSection(el.dataset.section);
        }
    });
    observer.observe(el);
});
```

### 3. Minify Assets

```bash
# CSS minification
npm install -g clean-css-cli
cleancss css/style.css -o css/style.min.css

# JS minification
npm install -g terser
terser js/app.js -o js/app.min.js
terser js/api.js -o js/api.min.js
```

## 🔐 Security Best Practices

1. **HTTPS Only** - Use HTTPS in production
2. **Content Security Policy** - Add CSP headers
3. **Input Validation** - Sanitize all inputs
4. **API Authentication** - Implement JWT/OAuth2
5. **Rate Limiting** - Prevent API abuse
6. **CORS Configuration** - Restrict to known origins

## 📱 Mobile Testing

```bash
# Test on mobile devices
# iOS Safari: Use ngrok to expose localhost

# Install ngrok
brew install ngrok

# Expose local server
ngrok http 3000

# Access from mobile browser using ngrok URL
```

## 🚀 Production Deployment

### Pre-deployment Checklist

- [ ] Update API endpoint to production URL
- [ ] Enable HTTPS certificate
- [ ] Configure CORS for production domain
- [ ] Setup error tracking (Sentry, LogRocket)
- [ ] Configure CDN for static assets
- [ ] Setup monitoring and alerts
- [ ] Enable caching headers
- [ ] Minify CSS and JavaScript
- [ ] Optimize images
- [ ] Test all features on staging

### Deployment Commands

```bash
# Clone repository
git clone <repo-url>
cd medchain-frontend

# Install dependencies (if any)
npm install

# Build/minify assets
npm run build

# Deploy to server
rsync -avz . user@server:/var/www/medchain-frontend/
```

---

**Ready to deploy? Start with Option 1 (Static File Server) for simplicity!**
