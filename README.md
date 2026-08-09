# Koh Lim Tat — Portfolio

**Live at [tat1109.github.io](https://tat1109.github.io)**

Backend software engineer working in C# and .NET. This site collects six projects
from five years of work — payment integrations, legacy modernisation, document
generation and SQL Server performance — with a write-up of each covering the
problem, the decisions and how it turned out.

Built with plain HTML, CSS and JavaScript. No framework, no build step, no
dependencies. Clone it and open `index.html`.

## Structure

```
index.html                              Home — about, work, experience, skills, contact
work/document-generation.html           .NET 6 report service + SQL performance fix
work/payment-transaction-history.html   Hong Kong FPS transaction history & QR payments
work/retailer365.html                   .NET 8 daily sales submission portal
work/purchase365.html                   Internal procurement store, .NET Framework → .NET 6
work/mri-customisation.html             MRI Property Management screens and reports
work/power-bi-reporting.html            Power BI reporting over property data
css/style.css                           Styling, light + dark theme
js/main.js                              Theme toggle, scroll reveal, active nav
assets/                                 Downloadable résumé
```

## Local development

No tooling required. Open `index.html` directly, or serve the folder if you'd
rather test over HTTP:

```bash
python -m http.server 8000
```

## Deployment

Published with GitHub Pages from `main` at the repository root. Pushing to `main`
redeploys. `.nojekyll` is present so Jekyll doesn't process the files.

## Updating the résumé

Replace `assets/Koh-Lim-Tat-Resume.pdf`, keeping the filename so the download link
on the site keeps working.

## A note on the projects

Everything described here was built for private employers. There's no source code
in this repository beyond the site itself, and no client names, schema or
credentials appear anywhere. Each case study is written at the level of detail I
can share, and says plainly which parts of a project were mine and which were a
colleague's.

## Contact

- Email — [tat1109.ltk@gmail.com](mailto:tat1109.ltk@gmail.com)
- LinkedIn — [koh-lim-tat](https://www.linkedin.com/in/koh-lim-tat/)
