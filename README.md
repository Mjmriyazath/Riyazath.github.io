# Riyazath Jaleel — Portfolio (static site)

A single-page portfolio built with plain HTML, CSS, and vanilla JS —
no framework, no build step, no server required.

## Preview locally

Just open `index.html` in a browser, or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy with GitHub Pages

**Option A — no config needed (recommended):**

1. Create a new GitHub repository and push everything in this folder to it:
   ```bash
   git init
   git add .
   git commit -m "Portfolio site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
2. On GitHub, go to **Settings → Pages**.
3. Under "Build and deployment", set **Source** to **Deploy from a branch**,
   branch **main**, folder **/ (root)**. Save.
4. Your site goes live at `https://<your-username>.github.io/<repo-name>/`
   within a minute or two.

**Option B — GitHub Actions (already set up for you):**

This repo includes `.github/workflows/deploy.yml`. If you'd rather deploy
via Actions instead of Option A:

1. Push the repo as above.
2. Go to **Settings → Pages** and set **Source** to **GitHub Actions**.
3. Every push to `main` will now automatically rebuild and redeploy
   the site — no manual steps after that.

Either option works; Option A is simpler, Option B is nicer if you plan
to add a build step later (e.g. a static site generator).

## Editing content

Everything is in `index.html` — there's no separate data file since this
is a static export (the original build used PHP templating; this version
is the plain-HTML output of that, ready to publish). To update text,
projects, or links, edit `index.html` directly and search for the
section you want (`<section id="work">`, `<section id="path">`, etc.).

## Structure

```
.
├── index.html               # entire page content
├── assets/
│   ├── css/style.css         # design system (colors, type, layout)
│   └── js/main.js             # scroll reveal + project filter chips
└── .github/workflows/deploy.yml   # optional GitHub Actions deploy
```

## Design notes

- Palette: deep petrol/teal background with copper and signal-teal
  accents — a nod to circuit diagrams and national infrastructure.
- The hero graphic is a small SVG node diagram showing Engineering,
  Security, and Design converging into one profile.
- Fonts: Space Grotesk (headings), IBM Plex Sans (body), IBM Plex Mono
  (labels/tags), loaded from Google Fonts.
"# Riyazath.github.io" 
