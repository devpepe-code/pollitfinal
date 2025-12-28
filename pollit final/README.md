# PolliT - Final Project

Complete prediction market MVP ready for deployment.

## Project Structure

```
pollit final/
├── preview.html          ← Main app (for Vercel/Netlify)
├── index.html            ← Redirects to preview.html
├── config.js             ← Backend URL configuration
├── vercel.json           ← Vercel deployment config
├── favicon.svg           ← App icon
├── terms-of-use.html     ← Terms page
├── backend/              ← Backend API server
├── contracts/            ← Smart contracts
├── frontend/             ← Frontend code (Next.js + preview.html)
└── docs/                 ← Documentation
```

## Quick Deploy

### To Vercel (via GitHub):
1. Upload `preview.html`, `index.html`, `config.js`, `vercel.json`, `favicon.svg`, `terms-of-use.html` to GitHub root
2. Vercel will auto-deploy

### To Netlify Drop (no GitHub):
1. Go to: https://app.netlify.com/drop
2. Drag the 6 files above onto the page
3. Done!

## Files Ready for Deployment

All deployment-ready files are at the **root level**:
- ✅ `preview.html` - Main application
- ✅ `index.html` - Entry point
- ✅ `config.js` - Backend configuration
- ✅ `vercel.json` - Vercel routing (fixed)
- ✅ `favicon.svg` - Icon
- ✅ `terms-of-use.html` - Terms

## Configuration

Update `config.js` with your backend URL after deploying backend.

## Backend Deployment

Deploy `backend/` folder separately to:
- Railway (recommended)
- Render
- Heroku

Then update `config.js` with the backend URL.
