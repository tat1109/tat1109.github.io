# Koh Lim Tat — Portfolio

**Live at [tat1109.github.io](https://tat1109.github.io)**

Backend developer working in C# and .NET. The site has seven project write-ups:
payment integrations, legacy rewrites, document generation, SQL Server tuning and
a public invoice-reading library.

Plain HTML, CSS and JavaScript with no build step. Clone it and open `index.html`.

## Structure

```
index.html                              Home: about, work, experience, skills, contact
work/invoice-ocr.html                   InvoiceOcr, dependency-free C# invoice reader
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

The site links to `assets/Koh-Lim-Tat-Resume.docx`. Replace that file and keep
the filename so the download link keeps working.

## A note on the projects

Apart from InvoiceOcr, everything described here was built for private employers.
There's no source code in this repository beyond the site itself, and no client names, schema or
credentials appear anywhere. Each case study is written at the level of detail I
can share, and says plainly which parts of a project were mine and which were a
colleague's.

## Contact

- Email: [tat1109.ltk@gmail.com](mailto:tat1109.ltk@gmail.com)
- LinkedIn: [koh-lim-tat](https://www.linkedin.com/in/koh-lim-tat/)
