# Campus Grab - Deployment Guide

## 🌐 Deploy to GitHub Pages (Frontend Only)

### Prerequisites
- GitHub account
- Node.js 16+

### Steps

1. **Build the frontend:**
```bash
cd frontend
npm run build
```

2. **Deploy to GitHub Pages:**
```bash
npm install --save-dev gh-pages
```

3. **Update package.json (frontend):**
```json
{
  "homepage": "https://Lee200772.github.io/campus-grab",
  "scripts": {
    "predeploy": "npm run build",
    "deploy": "gh-pages -d build"
  }
}
```

4. **Deploy:**
```bash
npm run deploy
```

5. **Enable GitHub Pages:**
- Go to repository settings
- Navigate to Pages
- Select `gh-pages` branch
- Save

## ☁️ Deploy Backend to Heroku

### Prerequisites
- Heroku account
- Heroku CLI

### Steps

1. **Login to Heroku:**
```bash
heroku login
```

2. **Create Heroku app:**
```bash
cd backend
heroku create your-campus-grab-backend
```

3. **Set environment variables:**
```bash
heroku config:set MONGODB_URI=your_mongodb_atlas_uri
heroku config:set JWT_SECRET=your_secret_key
heroku config:set NODE_ENV=production
```

4. **Add Procfile:**
```
web: node server.js
```

5. **Deploy:**
```bash
git push heroku main
```

## 🗄️ MongoDB Atlas Setup (Free Cloud Database)

1. **Create account:** https://www.mongodb.com/cloud/atlas
2. **Create cluster:** Select Free tier
3. **Get connection string:** Copy from "Connect" button
4. **Allow IP:** Add your IP address to whitelist
5. **Create database user:** Note username and password
6. **Update connection string format:**
```
mongodb+srv://username:password@cluster.mongodb.net/campus-grab?retryWrites=true&w=majority
```

## 🐳 Docker Deployment

### Deploy on AWS with ECS

1. **Create ECR repositories:**
```bash
aws ecr create-repository --repository-name campus-grab-backend
aws ecr create-repository --repository-name campus-grab-frontend
```

2. **Build and push images:**
```bash
docker build -t campus-grab-backend ./backend
docker tag campus-grab-backend:latest account-id.dkr.ecr.region.amazonaws.com/campus-grab-backend:latest
docker push account-id.dkr.ecr.region.amazonaws.com/campus-grab-backend:latest
```

3. **Deploy on ECS, EC2, or Kubernetes:**
- Follow AWS ECS/EC2 documentation
- Or use Google Cloud Run, Azure Container Instances

## 📱 Mobile Deployment

### React Native Version

```bash
npm install -g expo-cli
npx create-expo-app campus-grab-mobile
```

Update Socket.IO connection for mobile:
```javascript
const socket = io(process.env.REACT_APP_API_URL, {
  transportOptions: {
    polling: { extraHeaders: {} },
  },
});
```

### Build APK (Android)
```bash
eas build --platform android
```

### Build IPA (iOS)
```bash
eas build --platform ios
```

## 🔒 SSL/TLS Certificate

### With Let's Encrypt (Free)

```bash
certbot certonly --standalone -d yourdomain.com
```

### Configure Express for HTTPS

```javascript
import fs from 'fs';
import https from 'https';

const options = {
  key: fs.readFileSync('/path/to/private.key'),
  cert: fs.readFileSync('/path/to/certificate.crt'),
};

https.createServer(options, app).listen(443);
```

## 🔍 Monitoring & Logging

### PM2 for Process Management

```bash
npm install -g pm2

# Start application
pm2 start server.js --name "campus-grab-backend"

# Monitor
pm2 monit
pm2 logs
```

### Winston Logger Integration

```javascript
import winston from 'winston';

const logger = winston.createLogger({
  level: 'info',
  format: winston.format.json(),
  transports: [
    new winston.transports.File({ filename: 'error.log', level: 'error' }),
    new winston.transports.File({ filename: 'combined.log' }),
  ],
});
```

## 📊 Performance Optimization

### Frontend
- Enable GZIP compression
- Minify and compress assets
- Use CDN for static files
- Implement lazy loading

### Backend
- Enable caching (Redis)
- Use connection pooling
- Implement rate limiting
- Optimize database queries

## ✅ Pre-Deployment Checklist

- [ ] All environment variables set
- [ ] MongoDB connection verified
- [ ] Socket.IO CORS configured
- [ ] SSL certificate installed
- [ ] Database backups configured
- [ ] Error logging enabled
- [ ] Security headers added
- [ ] Rate limiting implemented
- [ ] CORS properly configured
- [ ] API authentication working

---

**Your Campus Grab is now production-ready! 🚀**
