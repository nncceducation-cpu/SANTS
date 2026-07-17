# SANTS — Southern Alberta Neonatal Transport Service

A clean, fast, mobile-friendly **static website** for the Southern Alberta Neonatal Transport
Service (SANTS). Plain semantic HTML + one shared `styles.css` — no framework, no build step.
Rebuilt from the SANTS content on the NNCC education platform and modelled on the design of
[sarnatnncc.ca](https://sarnatnncc.ca/).

## Pages
| File | Purpose |
|------|---------|
| `index.html` | Home — what SANTS is, RAAPID intro, quick links, catchment, feedback |
| `transport-process.html` | The 7 steps to a transport, the 4 questions, common reasons |
| `mobilizing.html` | Answering/triaging RAAPID calls, emergent/urgent/elective, Telehealth, OOP, NICU vs PICU |
| `referral-sites.html` | Level 0–3 site information + catchment map |
| `transport-modes.html` | Ground ambulance, fixed wing, STARS |
| `resources.html` | All documents, algorithms, checklists and SANTS courses |
| `404.html` | Friendly not-found page |

Shared assets: `styles.css`, `images/`, favicons, `robots.txt`, `sitemap.xml`.

## Editing
- Content lives directly in the `.html` files. To change wording, edit the file.
- Colours and spacing are controlled by the CSS variables at the top of `styles.css`
  (`--navy`, `--teal`, `--coral`, …). Change them there to rebrand the whole site at once.
- The navigation appears on every page — if you add a page, add it to the `<nav>` on **all**
  pages, the footer, and `sitemap.xml`.

## Local preview
Open `index.html` in a browser, or run a tiny local server from this folder:
```
python -m http.server 8000
```
then visit http://localhost:8000

## Deploy
See **DEPLOYMENT-GUIDE.md** for step-by-step GitHub Pages + custom domain instructions.

## Notes on links
- Document PDFs and the two SANTS courses are hosted on the Thinkific CDN (verified live).
- A few resources (Level 0 Supplies & Setup, Golden Hour Checklist, OOP Pathway, Second Team)
  live on the **AHS SharePoint** and require staff sign-in — these are labelled as such.
- Feedback and outreach use the existing **AHS REDCap** survey links.

© 2026 Calgary Newborn Neuro-Intensive Care Program · Alberta Health Services
