# John Brown Roofing & Construction

Static website for John Brown Roofing & Construction — San Marcos, TX.

**Live site:** https://johnbrownroofingandconstruction.com

## Stack
- Static HTML/CSS/JS — no build step required
- Deployed via GitHub Pages
- Contact form via Formspree (https://formspree.io/f/xzdyagob)

## File Structure
```
├── index.html          # Homepage
├── about.html          # About page
├── services.html       # Services page
├── portfolio.html      # Portfolio / photo gallery
├── testimonials.html   # Client reviews
├── contact.html        # Contact form
├── css/
│   └── style.css       # All styles (Theme C — Warm & Trustworthy)
├── js/
│   └── main.js         # Hamburger nav, scroll animations, lightbox, form
├── images/
│   └── (add client photos here)
└── CNAME               # Custom domain config
```

## Adding Photos
1. Drop images into the `/images/` folder via GitHub
2. In `portfolio.html`, replace placeholder divs with:
   ```html
   <img src="images/your-photo.jpg" alt="Project description">
   ```
3. Add `data-full="images/your-photo.jpg"` to the `.portfolio-item` div to enable lightbox
4. Same process for `about.html` (John's photo)

## Deploying to GitHub Pages
1. Go to repo **Settings → Pages**
2. Source: **Deploy from a branch**
3. Branch: `main` / `root`
4. Save — site goes live in ~60 seconds

## Custom Domain
The `CNAME` file is already set to `johnbrownroofingandconstruction.com`.
At John's domain registrar, update DNS:
- **A records** pointing to GitHub Pages IPs:
  - 185.199.108.153
  - 185.199.109.153
  - 185.199.110.153
  - 185.199.111.153
- Or add a **CNAME record**: `www` → `[your-github-username].github.io`
