# Deployment Guide

This project can be deployed on multiple platforms. Choose the one that works best for you.

## Option 1: Vercel (Recommended - Easiest)

Vercel is the best choice for Vite + React apps and offers free hosting with automatic deployments.

### Step 1: Push to GitHub
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/intelligent-timetable-assistant.git
git push -u origin main
```

### Step 2: Connect to Vercel
1. Go to [vercel.com](https://vercel.com)
2. Sign up or log in with GitHub
3. Click "Add New..." → "Project"
4. Select your GitHub repository
5. Click "Import"

### Step 3: Add Environment Variables
In the Vercel dashboard:
1. Go to Settings → Environment Variables
2. Add the following variables:
   - `VITE_GEMINI_API_KEY`: Your Gemini API key
   - `VITE_OPENAI_API_KEY`: Your OpenAI API key
   - `VITE_XAI_API_KEY`: Your xAI API key

### Step 4: Deploy
1. Click "Deploy"
2. Wait for the build to complete
3. Your app will be live at a URL like `https://your-app.vercel.app`

---

## Option 2: Netlify

Another excellent choice with free tier and continuous deployment.

### Step 1: Connect to Netlify
1. Go to [netlify.com](https://netlify.com)
2. Click "Add new site" → "Import an existing project"
3. Connect your GitHub account
4. Select your repository
5. Build command: `npm run build`
6. Publish directory: `dist`

### Step 2: Add Environment Variables
1. Go to Site settings → Build & deploy → Environment
2. Add your API keys:
   - `VITE_GEMINI_API_KEY`
   - `VITE_OPENAI_API_KEY`
   - `VITE_XAI_API_KEY`

### Step 3: Deploy
1. Click "Deploy site"
2. Your site will be live at a Netlify subdomain

---

## Option 3: GitHub Pages + GitHub Actions

Free hosting directly from GitHub with automatic CI/CD.

### Step 1: Update vite.config.ts
```typescript
export default defineConfig({
  base: '/intelligent-timetable-assistant/',
  // ... rest of config
});
```

### Step 2: Push to GitHub
1. Create a GitHub repository
2. Push your code to the `main` branch

### Step 3: Enable GitHub Pages
1. Go to repository Settings
2. Scroll to "Pages"
3. Select "GitHub Actions" as the source

### Step 4: Your site will be live at
`https://YOUR_USERNAME.github.io/intelligent-timetable-assistant/`

---

## Option 4: Docker + Any Cloud Provider

For more control, deploy using Docker.

### Step 1: Create Dockerfile
A Dockerfile is already created in the project root.

### Step 2: Build and Push Image
```bash
docker build -t intelligent-timetable-assistant .
docker tag intelligent-timetable-assistant:latest YOUR_REGISTRY/intelligent-timetable-assistant:latest
docker push YOUR_REGISTRY/intelligent-timetable-assistant:latest
```

### Step 3: Deploy to Cloud Providers
- **AWS**: ECS, App Runner, or Lightsail
- **Google Cloud**: Cloud Run or App Engine
- **Azure**: Container Instances or App Service
- **DigitalOcean**: App Platform
- **Railway.app**: Simple Git-based deployment

---

## Important Security Notes

⚠️ **Never expose API keys in your code!**

1. Always use environment variables for sensitive data
2. Vercel/Netlify/GitHub automatically encrypt environment variables
3. For local development, use `.env.local` (which is in `.gitignore`)
4. Rotate API keys if they're ever exposed

---

## Troubleshooting

### Build Fails
- Check that `npm run build` works locally
- Verify all environment variables are set in your deployment platform
- Check the build logs for specific errors

### API Keys Not Working
- Ensure `VITE_` prefix is used in environment variables
- Verify API keys are correctly set in deployment platform
- Check browser console for errors

### Site Shows 404 or Blank Page
- Verify the build output directory matches deployment settings
- For GitHub Pages, check the `base` URL in vite.config.ts
- Clear browser cache and hard refresh (Ctrl+Shift+R)

---

## Next Steps

After deployment:
1. Test all features with actual API calls
2. Monitor API usage and costs
3. Set up error tracking (e.g., Sentry)
4. Configure custom domain if needed
5. Enable HTTPS (automatic on Vercel/Netlify)
