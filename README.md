# Portfolio: Nikhat Jahan

Static site. No build step, no dependencies. `index.html` is at the top level.

## Files
- `index.html`: landing page with project cards
- `netflix-case-study.html`: Netflix Mobile case study
- `iqra-case-study.html`: Iqra Planner case study (screenshots `iqra-*.webp`, walkthrough `iqra-walkthrough.mp4`)
- `style.css` and images sit at the top level (relative paths)

## Deploy
Upload the whole folder to any static host: Netlify (drag and drop), GitHub Pages, Vercel, Cloudflare Pages, S3.
To preview locally: `python3 -m http.server` in this folder, then open http://localhost:8000

## External dependencies (not Claude)
- Google Fonts (Archivo, DM Sans) load from fonts.googleapis.com. Offline, the site falls back to system sans-serif.
- Uizard prototype link: https://app.uizard.io/p/d32ea207 (hosted by Uizard; it must stay published there).
- Iqra Planner live app: https://iqra-planner.vercel.app/login (hosted on Vercel).
- LinkedIn and mailto links.

## Nothing depends on Claude
No Claude runtime, scripts or API calls remain. The images were copied out of the Claude artifact into `assets/`.

## Adding a project
Copy `netflix-case-study.html`, edit it, and replace one "Next project: coming soon" card in `index.html` with a link to it.
