# Deployment Guide — Pragathi Public School

This repository is a zero-build single-page static website.

## Hosting Setup

Publish the repository root directly to GitHub Pages, Netlify, Cloudflare Pages, or Vercel with no build step.

## Pre-Launch Checklist

- [ ] **Active Images:** Keep the six active `.jpg` images inside `assets/images/` (`hero.jpg`, `assembly.jpg`, `classroom.jpg`, `computer-lab.jpg`, `cultural-event.jpg`, `sports.jpg`), as referenced by `index.html` and `style.css`.
- [ ] **SEO & Sitemap:** Uncomment and update the `Sitemap:` line in `robots.txt` once your live domain is configured.
- [ ] **Contact Details:** Double-check all `tel:` and `mailto:` links and office hours in `index.html`.
- [ ] **404 Page:** Verify missing routes serve `404.html`.
- [ ] **Verification:** Check mobile navigation drawer (`Escape` close, `aria-expanded`), smooth anchor scrolling, skip link focus, and HTTPS certificate.
