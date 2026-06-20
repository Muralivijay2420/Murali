# 🚀 Deploy to Vercel - 5 Minutes

This is the **fastest way** to get your AR app live with HTTPS + domain.

---

## Option 1: Deploy via Vercel Web (No Command Line)

### Step 1: Upload Files to GitHub

```bash
# Create a GitHub account (free): github.com
# Create new repository

# On your computer:
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/ar-photo-to-video.git
git push -u origin main
```

**No git?** Use this instead:
1. Go to https://github.com/new
2. Create repository
3. Click "Upload files"
4. Drag & drop all project files
5. Commit

### Step 2: Connect to Vercel

1. Go to https://vercel.com
2. Click "Sign up" (use GitHub account)
3. Click "Import Project"
4. Select your GitHub repository
5. Click "Import"
6. **Done!** Your app is live at `your-project.vercel.app`

**That's it.** HTTPS is automatic. Deployment happens automatically when you push to GitHub.

---

## Option 2: Deploy via Vercel CLI (Command Line)

```bash
# 1. Install Vercel CLI (one-time)
npm install -g vercel

# 2. From your project folder
cd ar-photo-to-video
vercel

# 3. Follow the prompts:
#    ? Set up and deploy? [Y/n] → Y
#    ? Which scope? → Your account
#    ? Link to existing project? [y/N] → N
#    ? What's your project name? → ar-photo-to-video
#    ? In which directory is your code? → .
#    ? Want to modify vercel.json? [Y/n] → N

# 4. Your app is live! You get a URL like:
# https://ar-photo-to-video-abc123.vercel.app
```

---

## Option 3: Deploy to Netlify (Also FREE)

1. Go to https://netlify.com
2. Click "Connect to Git"
3. Select "GitHub"
4. Find and select your repository
5. Click "Deploy"
6. **Done!** Get a URL like `ar-photo-to-video-abc123.netlify.app`

---

## ✅ After Deployment

### Test on Mobile Phone

1. Open your deployed URL on a phone
   - Example: `https://ar-photo-to-video-abc123.vercel.app`
2. Upload a detailed photo + video
3. Generate AR experience
4. Scan QR code with phone camera app (iOS) or Camera app (Android)
5. Should open and work!

### Share Your App

**Get Custom Domain (Optional)**

In Vercel:
1. Go to project settings
2. Domains section
3. Add custom domain (requires domain purchase or use free Vercel subdomain)

**Share Link:**
- Direct: `https://ar-photo-to-video-abc123.vercel.app`
- Users generate their own QR codes for each AR experience

---

## 🔄 Update Your App

**After making changes:**

```bash
# Commit changes to GitHub
git add .
git commit -m "Add new feature"
git push

# Vercel auto-deploys! (check vercel.com/dashboard)
# Takes 30-60 seconds to go live
```

No need to run `vercel` command again - just push to GitHub.

---

## 🆘 Deployment Issues

### "Build Failed"
**Check:**
- Are all `.html` and `.js` files in root directory?
- No `node_modules/` (Vercel handles this)
- No syntax errors in JavaScript

**Fix:**
```bash
# Validate JavaScript
node -c app.js
node -c ar-viewer.js
```

### "HTTPS not working"
Vercel provides HTTPS automatically. If you're seeing warnings:
- Clear browser cache
- Try incognito mode
- Check that URL starts with `https://` (not `http://`)

### "Camera not working"
HTTPS is required for camera access. Vercel provides this automatically, but:
- ❌ `http://localhost:8000` won't have camera permissions unless it's localhost
- ✅ `https://your-domain.vercel.app` will have camera permissions
- ✅ `http://localhost:8000` will have camera permissions (browser exception)

### "Files not found"
Make sure these files are at the root:
```
index.html
ar-viewer.html
app.js
ar-viewer.js
vercel.json (optional, already created)
```

Not in subfolders!

---

## 📊 Cost

| Service | Cost | What You Get |
|---------|------|-------------|
| Vercel | FREE | Unlimited deployments, HTTPS, CDN, 100 GB bandwidth/mo |
| Netlify | FREE | Same as Vercel, plus git auto-deploy |
| Domain | $10-15/year | Custom domain like `ar.yourname.com` |

---

## 🔐 Security Checklist

- ✅ HTTPS enabled (Vercel/Netlify auto)
- ✅ No API keys in code (everything client-side)
- ✅ IndexedDB data never leaves user's device
- ✅ No backend servers = no hacking surface

Your app is secure by default!

---

## 📈 Monitor Your App

### Vercel Dashboard

1. Go to https://vercel.com/dashboard
2. Click your project
3. See:
   - Deployments (track updates)
   - Analytics (bandwidth usage)
   - Error logs

### View Logs

```bash
# If using Vercel CLI:
vercel logs

# Shows recent deployments, errors, etc.
```

---

## 🎯 Next Steps

After deployment:

1. **Test on phones** (different devices, browsers)
2. **Share with friends** - they can upload their own photos/videos
3. **Customize** - edit colors, add features (see README.md)
4. **Monitor** - check Vercel dashboard for usage

---

## 💡 Pro Tips

**Tip 1: Free Email Alerts**
- Vercel can email you on deployment failures
- Settings → Notifications

**Tip 2: Preview Before Live**
- Each git branch gets its own preview URL
- Test changes before merging to main

**Tip 3: Rollback**
- Vercel keeps deployment history
- Click "Redeploy" on previous version if needed

---

## 📞 Support Links

- **Vercel Docs:** https://vercel.com/docs
- **Netlify Docs:** https://docs.netlify.com
- **GitHub Help:** https://docs.github.com

---

**Your app is live! 🎉**

Now users worldwide can:
1. Upload any photo + video
2. Get a QR code
3. Scan it with their phone
4. See the video play on top of the photo in AR

---

**Questions?** Check `README.md` for detailed docs or `DEVELOPMENT.md` for debugging.
