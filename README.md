# Overland Lender — Static Site

This repo contains a static website for Overland Lender / DREAM Financial Partners.

## Structure
- `index.html` — Home
- `about.html` — About + headshot
- `resources.html` — Investor Resources
- `agents.html` — Agent Portal
- `thank-you.html` — Post-submit page
- `assets/` — images (logo.png, headshot.jpg)

## Formspree Integration
Forms are configured to POST to: `https://formspree.io/f/mzzjorjr`

### Autoresponder (Confirmation Email)
Formspree sends a confirmation email when **Email after submission** is enabled in your Formspree project (Gold plan or above).

**Steps:**
1. Log in to Formspree → select your form → **Emails** tab.
2. Enable **Email after submission** (Autoresponse).
3. Set **Recipient field** to `email` (the form field name).
4. Subject: `We received your request — Overland Lender`  
5. Message template (paste as plain text or HTML):

```
Hey {{name | default: "there"}},

Thanks for reaching out to Overland Lender — we received your request and will reply shortly.
If you’d like to chat now, call or text (559) 250-2339.

— Santino DeFendis
Overland Lender • DREAM Financial Partners
NMLS #1718170 • Edge Home Finance NMLS #891464 • DRE #02085739
```

To reduce spam, a honeypot field `_gotcha` is included.

## Deploying to Netlify
### Option A: Drag-and-drop
1. Go to https://app.netlify.com → **Add new site** → **Deploy manually**.
2. Drag the **unzipped folder** in — get a `*.netlify.app` URL.

### Option B: Connect to GitHub
1. Create a new **GitHub repo** (public or private).
2. Upload all files to the root of the repo.
3. In Netlify: **Add new site** → **Import from Git** → pick the repo.
   - **Build command**: _none_
   - **Publish directory**: `/`

### Custom Domain (GoDaddy → Netlify)
In GoDaddy DNS:
- `www` — CNAME → `your-site-name.netlify.app`
- `@` — A records to `75.2.60.5` and `99.83.190.102`

Then in Netlify:
- **Domain settings** → **Add custom domain** → `overlandlender.com` and `www.overlandlender.com`
- Enable **Automatic HTTPS**.

## Editing
Edit the HTML files directly. No build step required.
