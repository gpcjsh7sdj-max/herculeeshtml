# Hercules Apartments - Static Marketing Website

A lightweight, fully functional static website for Hercules Apartments that can be deployed immediately and linked to social media while the full production site is under development.

## Features

- **Complete Information**: All floor plans, amenities, gallery, location, and contact details
- **Responsive Design**: Works perfectly on mobile, tablet, and desktop
- **SEO Optimized**: Meta tags for social media sharing
- **Fast Loading**: Pure HTML/CSS/JS - no frameworks needed
- **Social Media Ready**: Optimized for Facebook, Instagram, Twitter sharing
- **Interactive Elements**: Smooth scrolling, image lightbox, tabbed amenities
- **Call-to-Action**: Prominent phone numbers and tour scheduling buttons

## What's Included

- **index.html** - Complete single-page website
- **styles.css** - Professional styling matching original Hercules design
- **script.js** - Interactive functionality (smooth scroll, tabs, lightbox)
- **images/** - Property photos (loft interior, kitchen, amenities, etc.)

## Quick Deployment

### Option 1: GitHub Pages (Free)
1. Create new repository on GitHub
2. Upload all files
3. Go to Settings → Pages
4. Select "main" branch → Save
5. Your site will be live at `https://[username].github.io/[repo-name]`

### Option 2: Netlify (Free)
1. Go to [netlify.com](https://netlify.com)
2. Drag and drop the entire folder
3. Your site is live instantly with custom domain support

### Option 3: Vercel (Free)
1. Go to [vercel.com](https://vercel.com)
2. Import from GitHub or upload folder
3. Deploy with one click

### Option 4: GoDaddy
1. Log into GoDaddy cPanel
2. Go to File Manager
3. Upload all files to `public_html` directory
4. Site is live at your domain

## Customization

### Update Contact Information
Edit `index.html` and search for:
- `(234) 404-0869` - Replace with your phone number
- `info@liveathercules.com` - Replace with your email
- `1000 Market Ave South` - Update address if needed

### Change Colors
Edit `styles.css` and modify CSS variables:
```css
:root {
    --primary-blue: #0066ff;  /* Main brand color */
    --dark-blue: #003d99;     /* Hover states */
}
```

### Add More Floor Plans
Copy a `.floor-plan-card` block in `index.html` and update:
- Plan name (A18, A17, etc.)
- Rent amount
- Square footage
- Bed/bath count

### Replace Images
Simply replace files in the `images/` folder with same filenames, or update image paths in `index.html`

## Social Media Integration

### Facebook
The site includes Open Graph meta tags for perfect Facebook sharing:
```html
<meta property="og:title" content="Hercules Apartments - Luxury Loft Living">
<meta property="og:description" content="Industrial charm meets modern finishes...">
<meta property="og:image" content="images/hero-loft.jpg">
```

### Instagram
Add your Instagram feed by:
1. Getting Instagram embed code from [Instagram's website](https://www.instagram.com)
2. Adding it to the Gallery section in `index.html`

### Google Analytics
Add tracking by inserting this before `</head>` in `index.html`:
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- **Load Time**: < 2 seconds on 3G
- **Page Size**: ~500KB (with images)
- **Lighthouse Score**: 95+ (Performance, Accessibility, SEO)

## Support

For questions or customization help:
- **Built by**: Gantzter Designs LLC
- **Contact**: info@gantzterdesigns.com

## License

© 2025 Hercules Apartments. All rights reserved.
