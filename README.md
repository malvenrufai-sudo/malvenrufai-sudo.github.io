# Malven Rufai — Personal Website

A minimal, multipage personal website. Plain HTML + CSS, no build step.

## Files
- `index.html` — Home / About
- `experience.html` — Résumé: work, education, skills, awards
- `projects.html` — Projects (edit / add your own)
- `contact.html` — Contact details
- `styles.css` — Shared styling for every page
- `Malven Rufai CV.pdf` — Linked from the Experience page's "Download CV" button

## View it locally
Just double-click `index.html`, or run a local server from this folder:

```
python -m http.server 8000
```
Then open http://localhost:8000

## Editing
- **Text:** open any `.html` file and edit the words directly.
- **Add a project:** copy a `<article class="card">…</article>` block in `projects.html`.
- **Colours / fonts:** change the variables at the top of `styles.css` (`:root { … }`).

## Publishing (free options)
- **GitHub Pages:** push this folder to a repo, enable Pages on the `main` branch.
- **Netlify / Cloudflare Pages:** drag-and-drop this folder onto their dashboard.
- **Custom domain:** point it at whichever host you choose above.
