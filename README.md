# NC Contractor Exam Guide

Static study hub for the North Carolina general contractor exam: four plain-language guide pages plus a free 10-question Business & Law diagnostic.

## Pages

| File | Purpose |
| --- | --- |
| `index.html` | Home — links to the four guides and the diagnostic |
| `nc-gc-exam-no-experience.html` | Can you pass with no construction experience? |
| `nc-gc-exam-prep-course.html` | Prep course comparison (CPCC vs RocketCert vs Carolina Seminars) |
| `nc-gc-exam-books.html` | How many books are allowed in the exam room |
| `nc-gc-exam-prep-time.html` | Study timeline — is 4 weeks enough? |
| `diagnostic.html` | Free 10-question diagnostic (conversion landing page) |
| `404.html` | Fallback page for static hosts |

## Local preview

No build step, no dependencies — plain HTML/CSS/JS. Open `index.html` directly, or run:

```bash
python3 -m http.server 8000
# http://localhost:8000/
```

## Deploy

Publish this folder as-is to any static host.

- **GitHub Pages** — push to the repo, then Settings → Pages → Source: *Deploy from a branch* → `main` / `/ (root)`. `.nojekyll` is included.
- **Cloudflare Pages / Netlify / Vercel** — connect the repo or drag-and-drop the folder; no build command, output directory is the repo root.

## Before driving traffic

- The two waitlist forms on `diagnostic.html` are front-end only: they show a success message but do not send the email anywhere yet. Wire them to a real endpoint (Formspree, Google Forms, Resend, etc.) first.
- Exam facts, fees, and book lists were checked against official sources as of December 2026. Re-verify with NCLBGC and PSI before relying on them.
