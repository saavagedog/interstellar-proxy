# Koyeb Deployment Guide for Interstellar Proxy

## 🚀 Deploy to Koyeb

Koyeb is perfect for Node.js apps with automatic HTTPS and global CDN.

### Step 1: Prepare Your Project

1. **Create a GitHub repository:**
   - Go to https://github.com
   - Click "New repository"
   - Name it `interstellar-proxy`
   - Make it public or private
   - Upload all your project files

2. **Update package.json for production:**
```json
{
  "name": "interstellar",
  "version": "5.2.5",
  "scripts": {
    "start": "node index.js"
  },
  "engines": {
    "node": ">=18.0.0"
  }
}
```

### Step 2: Deploy to Koyeb

1. **Go to https://koyeb.com**
2. **Sign up** (free tier available)
3. **Click "New App"**
4. **Choose "GitHub"** as source
5. **Select your repository**
6. **Configure deployment:**

#### **Basic Settings:**
- **App name**: `interstellar-proxy`
- **Branch**: `main` (or `master`)
- **Build command**: `npm install`
- **Run command**: `npm start`
- **Port**: `3000`

#### **Environment Variables:**
```
NODE_ENV=production
PORT=3000
```

### Step 3: Advanced Configuration

#### **Dockerfile (Optional but Recommended):**
Create `Dockerfile` in your project root:

```dockerfile
FROM node:18-alpine

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm install --production

# Copy all files
COPY . .

# Expose port
EXPOSE 3000

# Start the app
CMD ["npm", "start"]
```

#### **koyeb.yml (Recommended):**
Create `koyeb.yml` in your project root:

```yaml
name: interstellar-proxy
services:
  - name: web
    source:
      type: github
      owner: YOUR_GITHUB_USERNAME
      repo: interstellar-proxy
      branch: main
    ports:
      - port: 3000
        protocol: http
        path: /
    instance_type: nano
    env:
      - key: NODE_ENV
        value: production
      - key: PORT
        value: "3000"
    regions:
      - was # Washington DC
      - fra # Frankfurt
      - sin # Singapore
```

### Step 4: Deploy

1. **Push to GitHub:**
```bash
git add .
git commit -m "Ready for Koyeb deployment"
git push origin main
```

2. **Deploy on Koyeb:**
- Click "Deploy App"
- Koyeb will build and deploy automatically
- Wait for deployment to complete

### Step 5: Access Your Proxy

Once deployed, you'll get:
- **Primary URL**: `https://interstellar-proxy-username.koyeb.app`
- **Global CDN**: Automatic HTTPS and fast loading worldwide
- **Multiple regions**: Your app runs in multiple data centers

### 🔧 Configuration Tips

#### **Custom Domain (Optional):**
1. Buy a domain (Namecheap, GoDaddy, etc.)
2. In Koyeb dashboard → "Domains"
3. Add your custom domain
4. Update DNS records as instructed

#### **Scaling:**
- **Free tier**: Nano instance (good for personal use)
- **Upgrade**: Larger instances for more users
- **Auto-scaling**: Available in paid plans

#### **Environment Variables for Security:**
```
# In Koyeb dashboard, add these for security:
BASIC_AUTH_USER=your_username
BASIC_AUTH_PASS=your_password
```

Then update your config.js to use environment variables:
```javascript
const config = {
  challenge: true,
  users: {
    [process.env.BASIC_AUTH_USER || 'rayan']: process.env.BASIC_AUTH_PASS || 'starpass123',
    leanne: "starpass123",
  },
};
```

### 📱 Share with Users

Your deployed proxy will be available at:
- **Koyeb URL**: `https://your-app-name.koyeb.app`
- **Custom domain**: If you set one up

**Share these credentials:**
- Username: `rayan`
- Password: `starpass123`
- Or: `leanne` / `starpass123`

### 🛠️ Troubleshooting

#### **Common Issues:**

1. **Build fails:**
   - Check package.json syntax
   - Ensure all dependencies are listed
   - Verify Node.js version compatibility

2. **App won't start:**
   - Check port is set to 3000
   - Verify start command in package.json
   - Check Koyeb logs for errors

3. **404 errors:**
   - Ensure static files are included in repo
   - Check file paths are correct
   - Verify routes in index.js

#### **View Logs:**
- Go to Koyeb dashboard
- Click your app
- Click "Logs" tab
- Check for error messages

### 💰 Cost

- **Free tier**: 750 hours/month (enough for personal use)
- **Paid plans**: Start at $5/month for more resources
- **Pay-as-you-go**: Only pay for what you use

### 🚀 Production Tips

1. **Use HTTPS** (Koyeb provides this automatically)
2. **Monitor usage** in Koyeb dashboard
3. **Set up alerts** for high traffic
4. **Backup your code** regularly
5. **Update dependencies** for security

### 🎯 Quick Summary

1. **Push code to GitHub**
2. **Create Koyeb app** from GitHub
3. **Set build/run commands**
4. **Deploy and wait**
5. **Share the URL** with users

Your Interstellar proxy will be live on Koyeb with automatic HTTPS and global CDN! 🌍✨
