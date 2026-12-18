# SmartTools Hub

A lightweight, static website starter containing 31 browser-based tools, 12 practical guides, editorial pages, SEO files and responsive styling.

## Quick start
This project is static HTML/CSS/JavaScript. No build step is required.

1. Replace `YOUR-DOMAIN.example` in canonical URLs, `robots.txt` and `sitemap.xml` with your real domain.
2. Set `contactEmail` in `assets/config.js` to a real monitored address.
3. Review every page and test every tool.
4. Deploy the contents of this folder to Cloudflare Pages or Vercel as a static site.
5. Connect your custom domain and verify the deployed URLs.
6. Submit `/sitemap.xml` in Google Search Console.
7. Apply for AdSense only after reviewing Google's current policies and confirming the site is complete and useful.

## Deployment
### Cloudflare Pages
Create a Pages project, connect your Git repository, choose the static/none framework preset, leave the build command empty and set the output directory to `/` (project root).

### Vercel
Import the repository as an Other project. Leave build command empty and set the output directory to `.`.

## Important configuration
- `assets/config.js`: configure the public contact email.
- `sitemap.xml`: replace placeholder domain.
- `robots.txt`: replace placeholder sitemap domain.
- All HTML files: replace `https://YOUR-DOMAIN.example` canonical URL.
- `ads.txt`: after approval, replace the comment with the exact record supplied in your AdSense account. Do not add a guessed publisher ID.
- No AdSense script, publisher ID, analytics ID or external tracking ID is included.

## Contact form
The contact form opens the visitor's email application using `mailto:` after `assets/config.js` has a contact email. It does not store submissions. If you want server-side submissions, connect a secure form provider and update the Privacy Policy to accurately describe it.

## QR code
The QR tool loads QRCode.js from cdnjs only when the visitor uses the feature. If you require a fully offline deployment, bundle a properly licensed QR library locally and update the script loader.

## Editing content
- Tool metadata: `assets/tools-data.js`
- Tool UI and calculations: `assets/site.js`
- Guide metadata: `assets/guides-data.js`
- Guide page content: individual HTML files in `guides/`
- Static pages: root-level HTML files

## AdSense readiness note
This is a technical and content foundation, not a guarantee of AdSense approval. Review content quality, accuracy, originality, privacy disclosures, consent requirements for your audience, site ownership and current Google Publisher Policies before applying. Add your own editorial review and improve content over time; do not publish thin or unreviewed pages merely to increase page count.
