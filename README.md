# OwnBrain Web

Minimal, product-first download landing page for [OwnBrain](https://github.com/shivamkushwaha5201-dotcom/OwnBrain).

## Structure

- `index.html` — Landing page markup, SEO/OpenGraph metadata, `v0.3.0-alpha` download links, and alpha/system disclosures
- `styles.css` — Pure white/black editorial styling, responsive layout, and reduced-motion-aware reveal transitions
- `main.js` — `IntersectionObserver` scroll reveal and sticky header state
- `vercel.json` — Static hosting configuration and security headers
- `assets/` — OwnBrain logo (`ownbrain.png`) and application screenshots (`onboarding.jpg`, `teacher-mode.jpg`)

## Local Preview

```bash
python3 -m http.server 4173 --bind 127.0.0.1
```

Open `http://127.0.0.1:4173/` in a browser.

## Deploy on Vercel

This project is a static site with no build step, database, or environment variables.

1. Go to [Vercel](https://vercel.com/new) and import the `OwnBrain-Web` GitHub repository.
2. Keep **Framework Preset** set to **Other**.
3. Leave **Build Command** empty and **Output Directory** as `.` (or default).
4. Click **Deploy**.

## License & Credits

OwnBrain is based on [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) by Mintplex Labs Inc. and contributors under the MIT license. See the main [OwnBrain repository](https://github.com/shivamkushwaha5201-dotcom/OwnBrain) for `LICENSE` and `THIRD_PARTY_NOTICES.md`.
