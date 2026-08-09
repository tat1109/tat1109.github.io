# Koh Lim Tat — Portfolio

Static portfolio site. Plain HTML, CSS and JavaScript — no framework, no build step,
no dependencies. Open `index.html` in a browser and it works.

## Structure

```
index.html                          Home: hero, work, experience, skills, approach, contact
work/document-generation.html       Case study — flagship (includes the SQL performance win)
work/payment-transaction-history.html
work/retailer365.html
work/purchase365.html
work/mri-customisation.html
css/style.css                       All styling, light + dark theme
js/main.js                          Theme toggle, scroll reveal, active nav
assets/Koh-Lim-Tat-Resume.pdf       Downloadable résumé
```

## Publishing to GitHub Pages

Create a repository named exactly `tat1109.github.io`, then:

```bash
git init
git add .
git commit -m "Portfolio site"
git branch -M main
git remote add origin https://github.com/tat1109/tat1109.github.io.git
git push -u origin main
```

In the repo: **Settings → Pages → Source: Deploy from a branch → main / (root)**.
Live at `https://tat1109.github.io` within a few minutes.

## Updating the résumé

Replace `assets/Koh-Lim-Tat-Resume.pdf`, keeping the same filename so the
download link keeps working.

## Confidentiality

All work described was done for private employers. This site contains no source code,
no schema, no credentials, and no client or vendor-customer names. Keep it that way.
