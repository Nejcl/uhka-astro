# UHKA Website - cPanel Deployment Guide

## 📋 Prerequisites

Before deploying, make sure you have:
- cPanel login credentials
- FTP/SFTP access or File Manager access in cPanel
- Your domain configured in cPanel

## 🌐 Handling Multiple Domains

You have two domains:
1. `gospodinjski-servis.si` (Primary - matches your email)
2. `gospodinjskiservis.si` (Secondary)

### Step 1: Configure in cPanel

1.  Log in to **cPanel**.
2.  Go to the **Domains** section.
3.  Click on **Domains** (or "Aliases" in older cPanel versions).
4.  Make sure your primary domain (`gospodinjski-servis.si`) is listed as the **Main Domain** or is pointing to `public_html`.
5.  Click **Create A New Domain**.
6.  Enter `gospodinjskiservis.si`.
7.  **IMPORTANT:** Ensure the "Document Root" is set to the **SAME** directory as your primary domain (usually `public_html`).
    *   Uncheck "Share document root" if you want it separate (NOT recommended for this case).
    *   We want both domains to serve the same files.

### Step 2: SEO & Redirection (Already handled)

I have updated the `.htaccess` file to automatically redirect visitors from `gospodinjskiservis.si` to `gospodinjski-servis.si`.
*   This is best for **SEO** (prevents "duplicate content" penalties from Google).
*   Users typing either domain will end up on the correct site.

## 🚀 Deployment Steps

### Step 1: Prepare Production Files

Your production files are already built and located in:
```
c:\wamp64\www\uhka\uhka-astro\dist\
```

### Step 2: Access cPanel

1. Log in to your cPanel account
2. Navigate to **File Manager**
3. Go to the `public_html` directory (or your domain's root directory)

### Step 3: Upload Files

**Option A: Using File Manager (Recommended for beginners)**

1. In cPanel File Manager, navigate to `public_html`
2. Delete any existing files (if this is a fresh install)
3. Click **Upload** button
4. Select all files from `c:\wamp64\www\uhka\uhka-astro\dist\`
5. Upload all files and folders

**Option B: Using FTP Client (FileZilla, WinSCP, etc.)**

1. Connect to your server using FTP credentials
2. Navigate to `public_html` directory
3. Upload all contents from `dist` folder to `public_html`
4. Ensure all files and folders are transferred

### Step 4: Create .htaccess File

Create a `.htaccess` file in your `public_html` directory with the following content:

```apache
# Enable rewrite engine
RewriteEngine On

# Force HTTPS (optional but recommended)
RewriteCond %{HTTPS} off
RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]

# Remove .html extension
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^([^\.]+)$ $1.html [NC,L]

# Handle trailing slashes
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.*)/$ /$1 [L,R=301]

# Redirect old paths
RewriteRule ^domv/?$ / [R=301,L]
RewriteRule ^index\.php$ / [R=301,L]
RewriteRule ^home/?$ / [R=301,L]

# Handle 404 errors by redirecting to homepage
ErrorDocument 404 https://gospodinjski-servis.si/

# Serve index.html for directory requests
DirectoryIndex index.html

# Enable compression
<IfModule mod_deflate.c>
  AddOutputFilterByType DEFLATE text/html text/plain text/xml text/css text/javascript application/javascript application/json
</IfModule>

# Browser caching
<IfModule mod_expires.c>
  ExpiresActive On
  ExpiresByType image/jpg "access plus 1 year"
  ExpiresByType image/jpeg "access plus 1 year"
  ExpiresByType image/gif "access plus 1 year"
  ExpiresByType image/png "access plus 1 year"
  ExpiresByType image/webp "access plus 1 year"
  ExpiresByType text/css "access plus 1 month"
  ExpiresByType application/javascript "access plus 1 month"
  ExpiresByType text/javascript "access plus 1 month"
</IfModule>

# Security headers
<IfModule mod_headers.c>
  Header set X-Content-Type-Options "nosniff"
  Header set X-Frame-Options "SAMEORIGIN"
  Header set X-XSS-Protection "1; mode=block"
</IfModule>
```

### Step 5: Verify File Structure

Your `public_html` directory should look like this:

```
public_html/
├── .htaccess
├── index.html
├── uhka-logo.png
├── en/
│   └── index.html
└── _astro/
    ├── (CSS files)
    └── (JS files)
```

### Step 6: Test Your Website

1. Open your browser
2. Navigate to your domain (e.g., `https://yourdomain.com`)
3. Test the Slovenian version: `https://yourdomain.com/`
4. Test the English version: `https://yourdomain.com/en/`
5. Test the language switcher
6. Verify all sections load correctly

## ✅ Checklist

- [ ] Production build completed (`npm run build`)
- [ ] All files uploaded to `public_html`
- [ ] `.htaccess` file created and configured
- [ ] Slovenian version accessible
- [ ] English version accessible (`/en/`)
- [ ] Language switcher working
- [ ] All images loading correctly
- [ ] Contact form displays correctly
- [ ] Mobile responsive design working
- [ ] HTTPS enabled (if applicable)

## 🔧 Troubleshooting

### Issue: 404 Error on /en/ page

**Solution:** Make sure the `en` folder with `index.html` is uploaded correctly.

### Issue: Styles not loading

**Solution:** 
1. Check that the `_astro` folder is uploaded
2. Clear browser cache
3. Verify file permissions (644 for files, 755 for directories)

### Issue: Images not showing

**Solution:**
1. Verify `uhka-logo.png` is in the root directory
2. Check file permissions
3. Clear browser cache

### Issue: .htaccess not working

**Solution:**
1. Verify Apache mod_rewrite is enabled (contact hosting support)
2. Check file permissions (644)
3. Ensure the file is named exactly `.htaccess` (with the dot)

## 📱 Post-Deployment

After successful deployment:

1. **Test on multiple devices:**
   - Desktop browsers (Chrome, Firefox, Safari, Edge)
   - Mobile devices (iOS, Android)
   - Tablets

2. **Test all functionality:**
   - Navigation links
   - Language switcher (SL ↔ EN)
   - Contact form
   - Smooth scrolling
   - All sections visible

3. **SEO Verification:**
   - Submit sitemap to Google Search Console
     - URL: `https://gospodinjski-servis.si/sitemap-index.xml`
   - Verify meta tags are present
   - Check page load speed

## 🔄 Future Updates

To update your website:

1. Make changes to your source files
2. Run `npm run build`
3. Upload only the changed files from `dist` folder to cPanel
4. Clear browser cache to see changes

## 📞 Support

If you encounter issues:
- Contact your hosting provider for cPanel-specific issues
- Check Apache error logs in cPanel
- Verify PHP version compatibility (if needed)

---

**Deployment Date:** {DATE}
**Website:** UHKA - Professional Cleaning Services
**Languages:** Slovenian (SL) & English (EN)
