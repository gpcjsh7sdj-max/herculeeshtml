# Deployment Guide - Hercules Apartments Static Site

## Fastest Deployment (5 Minutes)

### Netlify Drop (Recommended for Speed)

1. **Go to Netlify**: Visit [app.netlify.com/drop](https://app.netlify.com/drop)
2. **Drag & Drop**: Drag the entire `hercules-static-site` folder onto the page
3. **Done!**: Your site is live instantly with a URL like `https://random-name-12345.netlify.app`
4. **Custom Domain** (Optional): Click "Domain settings" to add your own domain

**Advantages**:
- No account needed for first deployment
- Instant HTTPS
- Global CDN
- Free forever

---

## GitHub Pages (Best for Version Control)

### Step 1: Create Repository
```bash
cd hercules-static-site
git init
git add .
git commit -m "Initial commit: Hercules Apartments static site"
```

### Step 2: Push to GitHub
```bash
# Create repo on GitHub.com first, then:
git remote add origin https://github.com/YOUR-USERNAME/hercules-apartments.git
git branch -M main
git push -u origin main
```

### Step 3: Enable GitHub Pages
1. Go to repository Settings
2. Click "Pages" in left sidebar
3. Source: "Deploy from a branch"
4. Branch: `main`, Folder: `/ (root)`
5. Click "Save"

**Your site will be live at**: `https://YOUR-USERNAME.github.io/hercules-apartments/`

---

## GoDaddy Hosting

### Via File Manager
1. Log into GoDaddy account
2. Go to "Web Hosting" → "Manage"
3. Click "File Manager"
4. Navigate to `public_html` directory
5. Upload all files from `hercules-static-site` folder
6. Visit your domain - site is live!

### Via FTP
1. Get FTP credentials from GoDaddy cPanel
2. Use FileZilla or any FTP client
3. Connect to your server
4. Upload all files to `public_html`
5. Done!

---

## Vercel (Best for Performance)

1. **Install Vercel CLI** (optional):
   ```bash
   npm install -g vercel
   cd hercules-static-site
   vercel
   ```

2. **Or use Web Interface**:
   - Go to [vercel.com](https://vercel.com)
   - Click "New Project"
   - Import from GitHub or upload folder
   - Click "Deploy"

**Advantages**:
- Fastest global CDN
- Automatic HTTPS
- Perfect Lighthouse scores
- Free tier includes custom domains

---

## Custom Domain Setup

### For Netlify/Vercel
1. Go to domain settings in dashboard
2. Add your custom domain (e.g., `www.liveathercules.com`)
3. Update DNS records at your domain registrar:
   ```
   Type: CNAME
   Name: www
   Value: [provided by Netlify/Vercel]
   ```

### For GoDaddy
- Domain is automatically connected if hosting with GoDaddy
- Just upload files to `public_html`

---

## Testing Before Going Live

### Local Testing
```bash
cd hercules-static-site
python3 -m http.server 8000
# Visit: http://localhost:8000
```

### Mobile Testing
1. Deploy to Netlify/Vercel
2. Open URL on your phone
3. Test all buttons and forms
4. Check image loading

---

## Post-Deployment Checklist

- [ ] Test all phone number links on mobile
- [ ] Verify email links open correctly
- [ ] Check Google Maps embed loads
- [ ] Test floor plan "Schedule Tour" buttons
- [ ] Verify images load on slow connection
- [ ] Test on iPhone Safari and Android Chrome
- [ ] Share on Facebook - check preview
- [ ] Share on Instagram story - check appearance
- [ ] Add Google Analytics tracking code
- [ ] Submit sitemap to Google Search Console

---

## Social Media Sharing

### Facebook
1. Go to [Facebook Debugger](https://developers.facebook.com/tools/debug/)
2. Enter your site URL
3. Click "Scrape Again" to refresh preview
4. Share on your Facebook page

### Instagram
- Add link to Instagram bio
- Share in Instagram stories with "Swipe Up" (if available)
- Create posts with "Link in bio" caption

### Twitter
- Tweet with your site URL
- Twitter will automatically show preview card
- Pin the tweet to your profile

---

## Troubleshooting

**Images not loading?**
- Check that `images/` folder is uploaded
- Verify image paths in `index.html` are correct

**Phone links not working?**
- Ensure links are formatted: `<a href="tel:2344040869">`
- Test on actual mobile device (doesn't work on desktop)

**Google Maps not showing?**
- Check iframe embed code in `index.html`
- Ensure no ad blockers are interfering

---

## Need Help?

Contact Gantzter Designs LLC:
- Email: info@gantzterdesigns.com
- Phone: [Your contact number]

Built with ❤️ for Hercules Apartments
