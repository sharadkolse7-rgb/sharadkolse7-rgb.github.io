# Sharad Kolse — Portfolio Site

Static portfolio site for Sharad Kolse, Senior Data Scientist (Credit Risk, PD Scorecards, IFRS 9).

Live projects linked:
- PD Scorecard + Monitoring: https://credit-risk-pd-monitoring-sharad.streamlit.app/
- IFRS 9 ECL Engine: https://ifrs9-ecl-engine-sharad.streamlit.app/

Portfolio projects use synthetic data, labelled honestly on the site.

## Structure

- `index.html` — single-page site
- `assets/style.css` — dark navy fintech theme matching the dashboards
- `assets/main.js` — minimal, no tracking
- `.nojekyll` — required for GitHub Pages static serving

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy to GitHub Pages

1. Create a public GitHub repo, for example `sharadkolse-portfolio-site`, under `sharadkolse7-rgb`.
2. Push the contents of this folder to the `main` branch (keep `index.html` at repo root).
3. In the repo, go to **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
5. Wait for the Pages URL, expected: `https://sharadkolse7-rgb.github.io/sharadkolse-portfolio-site/`
6. Open the URL and verify hero, project links, and mobile layout before sharing it on CV or LinkedIn.
7. Optional later: add a custom domain in Settings → Pages and update the canonical/OpenGraph URLs in `index.html`.

Do not publish until Sharad approves the final site and repo name.
