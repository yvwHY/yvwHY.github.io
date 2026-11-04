# Portfolio site — Yu-Ting Liao

A self-contained static site. No build step, no dependencies (fonts load from Google Fonts).
Live at https://yvwhy.github.io/

```
site/
├── index.html          ← home: statement, Solo Choir video, selected work by question
├── work.html           ← all projects, tag filter, by-project / by-question views
├── about.html          ← bio, background, embedded CV, contact
├── solo-choir.html     ← case study (MA final project)
├── bonnet.html         ← case study
├── fabri-form.html     ← case study
├── gesture-float.html  ← case study
├── cv.html / cv.pdf    ← CV (web version, and a PDF printed from it)
├── styles.css          ← design system (black and white, Space Grotesk + Archivo + JetBrains Mono)
├── main.js             ← mobile menu, scroll reveal, lightbox, work filter, CV auto-height
└── media/              ← compressed stills; videos are Vimeo embeds
```

## Preview locally
Serve the folder so relative paths work:

```bash
cd site
python3 -m http.server 8000      # then open http://localhost:8000
```

## Edit content
- All copy lives directly in the HTML files.
- Project categories on the Work page come from each card's `data-tags`; the filter buttons and counts are built from them in `main.js`.
- Colours, type and spacing are in `styles.css` `:root`.
- After changing `styles.css` or `main.js`, bump the `?v=` query on their links in every page so browsers fetch the new file.

## CV
`cv.html` mirrors the master CV document. To regenerate `cv.pdf`:

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --no-pdf-header-footer --print-to-pdf="$PWD/cv.pdf" "file://$PWD/cv.html"
```

## Deploy
GitHub Pages from the `main` branch root. Commit and push; the site updates in about a minute.
