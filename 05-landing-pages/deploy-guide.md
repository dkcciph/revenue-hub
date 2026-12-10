# Free Deployment Guide — GitHub Pages

Deploy all 4 landing pages for free using GitHub Pages. Zero cost, custom domain optional.

---

## Option 1: GitHub Pages (Recommended — Completely Free)

### Step 1: Create a GitHub Account
1. Go to [github.com](https://github.com) and sign up (free)
2. Verify your email

### Step 2: Create a New Repository
1. Click the **+** button → **New repository**
2. Name it: `yourname.github.io` (replace "yourname" with your GitHub username)
3. Set it to **Public**
4. Check **"Add a README file"**
5. Click **Create repository**

### Step 3: Upload Your Files
1. In your new repo, click **"Add file"** → **"Upload files"**
2. Drag the entire contents of the `05-landing-pages` folder:
   ```
   freelance-services/index.html
   digital-products/index.html
   link-in-bio/index.html
   lead-magnet/index.html
   ```
3. Click **"Commit changes"**

### Step 4: Enable GitHub Pages
1. Go to **Settings** → **Pages** (left sidebar)
2. Under "Source", select **"Deploy from a branch"**
3. Branch: **main**, folder: **/ (root)**
4. Click **Save**

### Step 5: Access Your Sites
After 1-2 minutes, your pages will be live at:
- `https://yourname.github.io/freelance-services/`
- `https://yourname.github.io/digital-products/`
- `https://yourname.github.io/link-in-bio/`
- `https://yourname.github.io/lead-magnet/`

---

## Option 2: Netlify (Also Free)

### Step 1: Netlify Drop
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag the entire `05-landing-pages` folder onto the page
3. Your site is instantly live with a random Netlify URL

### Step 2: Customize URL
1. Click **"Site settings"** → **"Change site name"**
2. Set it to something memorable: `yourname-services.netlify.app`

---

## Option 3: Vercel (Also Free)

1. Go to [vercel.com](https://vercel.com) and sign up with GitHub
2. Click **"New Project"** → **"Import"** your GitHub repo
3. Deploy — it's automatic

---

## Setting Up a Custom Domain (Optional, $10-15/year)

### Free subdomain options:
- **Freenom**: Free .tk, .ml, .ga, .cf domains (limited availability)
- **is-a.dev**: Free `yourname.is-a.dev` subdomain for developers

### Paid domains ($10-15/year):
1. Buy from **Namecheap**, **Cloudflare**, or **Google Domains**
2. In your DNS settings, add:
   - Type: `CNAME`
   - Name: `www`
   - Value: `yourname.github.io`
3. In GitHub repo → Settings → Pages → Custom domain → enter your domain
4. Check **"Enforce HTTPS"**

---

## Setting Up Forms (Free)

### Formspree (Free tier: 50 submissions/month)
1. Go to [formspree.io](https://formspree.io) and sign up
2. Create a new form
3. Copy your form endpoint (looks like `https://formspree.io/f/xabcdefg`)
4. Replace `YOUR_FORM_ID` in the HTML files with your form ID

### Alternative: Getform.io (Free tier: 50 submissions/month)
1. Go to [getform.io](https://getform.io)
2. Create an endpoint
3. Replace the form action URL

---

## Setting Up Email Capture (Free)

### Mailchimp (Free tier: 500 contacts)
1. Sign up at [mailchimp.com](https://mailchimp.com)
2. Create an audience
3. Go to **Signup forms** → **Embedded forms**
4. Copy the form action URL
5. Replace `YOUR_MAILCHIMP_OR_CONVERTKIT_URL` in digital-products/index.html

### ConvertKit (Free tier: 10,000 subscribers)
1. Sign up at [convertkit.com](https://convertkit.com)
2. Create a form
3. Get the form action URL
4. Same replacement as above

---

## Connecting Buy Buttons to Gumroad (Free to list)

1. Sign up at [gumroad.com](https://gumroad.com) (free, they take 10% per sale)
2. Create a product for each digital item
3. Copy each product's URL
4. Replace the `href="https://gumroad.com"` links in digital-products/index.html

---

## Quick Customization Checklist

Before deploying, search and replace these placeholders:

| Find | Replace With |
|------|-------------|
| `DevCraft` | Your brand name |
| `CreateKit` | Your shop name |
| `Your Name` | Your actual name |
| `@yourhandle` | Your social media handle |
| `your-email@example.com` | Your email address |
| `YOUR_FORM_ID` | Your Formspree form ID |
| `YOUR_MAILCHIMP_OR_CONVERTKIT_URL` | Your email service URL |
| `https://gumroad.com` | Your actual Gumroad product URLs |
| `https://twitter.com` | Your Twitter/X profile URL |
| `https://linkedin.com` | Your LinkedIn profile URL |
| `https://youtube.com` | Your YouTube channel URL |
| `https://instagram.com` | Your Instagram profile URL |
| `https://github.com` | Your GitHub profile URL |
| `https://medium.com` | Your blog URL |
| `https://discord.gg` | Your Discord invite URL |
| `YN` (avatar) | Your initials |

---

## Performance Checklist

All pages already include:
- [x] Mobile-responsive design
- [x] SEO meta tags
- [x] Open Graph social sharing tags
- [x] No external JS dependencies
- [x] Minimal CSS (embedded, no extra requests)
- [x] Google Fonts (only Inter, preconnected)
- [x] Fast loading (single file per page)

## Analytics (Free)

Add this before `</head>` on each page:

### Google Analytics (free)
```html
<!-- Replace G-XXXXXXXXXX with your GA4 measurement ID -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

### Alternative: Plausible (free self-hosted, $9/mo hosted)
```html
<script defer data-domain="yourdomain.com" src="https://plausible.io/js/script.js"></script>
```
