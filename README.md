# SocialShield Advisory site

## Deploy on GitHub Pages
1. Create a repo and upload everything in this folder (keep the hidden .nojekyll file).
2. Settings > Pages > Deploy from a branch > main / root > Save.
3. Live at https://USER.github.io/REPO/ . All links are relative, so it works in a repo subfolder or on a custom domain, and every page works on refresh.

## Add images with no code or path changes
Upload image files into the repo root (next to this README) using these exact names. Any of .webp .jpg .png .jpeg .svg works. Use .webp under about 300 KB for speed.

| File name | Where it appears |
|---|---|
| hero | Home page hero background |
| about | Photo band on the About page |
| favicon | Browser tab icon |
| service-contract-review | Hero of that service page |
| service-custom-agreements | " |
| service-content-compliance | " |
| service-brand-negotiations | " |
| service-creator-protection | " |
| service-team-agreements | " |
| service-trademark-protection | " |
| service-contract-rewriting | " |
| article-in-perpetuity | Article card and article page |
| article-90-day-payment-trap | " |
| article-disclose-before-posting | " |
| article-protect-your-name | " |

Missing images simply keep the built-in artwork. After uploading a new image, close the tab and reopen the site (found and missing images are remembered for the browser session).

## Before launch
- Edit CONFIG at the top of site.js: WhatsApp number, email, optional FORM_ENDPOINT (e.g. Formspree) to receive forms with files.
- Replace YOUR-DOMAIN in sitemap.xml and robots.txt.
- Replace the placeholder address in contact/index.html.
- Social share images (og:image) need an absolute URL, so add one in the page head once you have a domain.
