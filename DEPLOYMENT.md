# Deployment Guide

## Quick Deploy to Netlify (Recommended)

### Step 1: Push to GitHub

```bash
# Initialize git (if not already done)
git init

# Add all files
git add .

# Create initial commit
git commit -m "Initial commit: LHR Pre-Alert frontend app"

# Create main branch
git branch -M main

# Add remote
git remote add origin https://github.com/YOUR_USERNAME/lhr-prealert.git

# Push to GitHub
git push -u origin main
```

### Step 2: Connect to Netlify

1. Go to [netlify.com](https://netlify.com)
2. Sign up / Log in
3. Click "Add new site"
4. Select "Import an existing project"
5. Choose "GitHub"
6. Authorize Netlify
7. Select the `lhr-prealert` repository
8. Netlify auto-detects settings from `netlify.toml`:
   - Build command: `npm run build`
   - Publish directory: `.next`
9. Click "Deploy"

### Step 3: Done! 🎉

Your app is now deployed. Netlify automatically:
- ✅ Deploys on every git push to main
- ✅ Uses the included `.next/` production build
- ✅ Provides a live URL (e.g., `https://lhr-prealert-abc123.netlify.app`)
- ✅ Manages SSL certificates (HTTPS automatic)

---

## Configuration Files

### netlify.toml

The `netlify.toml` file contains all Netlify settings:

```toml
[build]
  command = "npm run build"
  publish = ".next"

[dev]
  command = "npm run dev"
  port = 3000

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

### .gitignore

Configured to commit the `.next/` production build for direct deployment.

---

## Custom Domain (Optional)

1. In Netlify Dashboard → Site settings → Domain management
2. Click "Add domain"
3. Enter your custom domain
4. Update DNS records (if needed)
5. Netlify auto-renews SSL certificates

---

## Environment Variables

**None required!** This is a pure frontend application.

No GMAIL_USER, GMAIL_APP_PASSWORD, or other secrets needed.

---

## Manual Deployment (Without GitHub)

If you prefer not to use GitHub:

### Option 1: Netlify CLI

```bash
npm install -g netlify-cli
netlify login
netlify deploy --prod
```

### Option 2: Direct Upload

1. Build locally: `npm run build`
2. Upload `.next` folder to your hosting
3. Point domain to the uploaded files

---

## Updating After Deployment

### Via GitHub (Automatic)

```bash
# Make changes locally
git add .
git commit -m "Update: Description of changes"
git push origin main
```

Netlify automatically detects the push and redeployed within seconds.

### Via Netlify CLI (Manual)

```bash
npm run build
netlify deploy --prod
```

---

## Performance Optimization

The production build (`.next/`) includes:
- ✅ Minified JavaScript
- ✅ Optimized CSS
- ✅ Code splitting
- ✅ Image optimization
- ✅ Static pre-rendering

No additional optimization needed.

---

## Rollback Previous Deployment

If something goes wrong:

1. Go to Netlify Dashboard
2. Click "Deployments"
3. Find the previous working deployment
4. Click "..." → "Restore"
5. Confirm

Or via Git:
```bash
git revert HEAD
git push origin main
```

---

## Monitoring & Logs

### In Netlify Dashboard

- View deployment status
- Check build logs
- Monitor site traffic
- Configure notifications

### GitHub Actions (Optional)

Add automated testing:

1. Create `.github/workflows/test.yml`
2. Run tests on every push
3. Prevent deploy if tests fail

---

## Troubleshooting

### Build Fails

1. Check build logs in Netlify
2. Run locally: `npm run build`
3. Fix any errors
4. Push to GitHub

### Deploy Shows Old Version

- Clear Netlify cache: Site settings → Build & deploy → Delete site
- Redeploy: Trigger deploy manually or push again

### HTTPS Not Working

- Usually auto-enabled in 24 hours
- Verify domain DNS is correct
- Check Netlify certificate status

---

## File Structure on Deployment

After deployment, Netlify serves:

```
.next/
├── static/        # JavaScript/CSS bundles
├── server/        # Server-side code
└── public/        # Static assets
```

All files are optimized and minified.

---

## Next Steps

1. ✅ Push to GitHub
2. ✅ Connect to Netlify
3. ✅ Deploy
4. ✅ Test the live app
5. ✅ Share the URL with your team

---

**Deployment Status:** Ready to Deploy ✅

**Created:** June 22, 2026  
**For:** LHR Pre-Alert Frontend Application
