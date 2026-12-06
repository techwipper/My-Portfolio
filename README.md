# Jude Omoja — Portfolio

A single-file, dependency-free personal portfolio site. Everything (CSS, JavaScript, icons)
is inline, so it works offline, loads instantly, and needs no build step.

## Files

| File | Purpose |
|---|---|
| `index.html` | The entire site — open it in any browser |

## Preview locally

Just open `index.html` in your browser, or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy it (free)

The fastest way to get a live URL is **GitHub Pages** — you already have a
`My-Portfolio` repo:

1. Put `index.html` in the root of the repo (replace the empty one).
2. On GitHub: **Settings → Pages → Build and deployment**
   - Source: **Deploy from a branch**
   - Branch: **main**, folder: **/ (root)**
   - Save.
3. In a minute or two your site is live at:
   `https://techwipper.github.io/My-Portfolio/`

Other one-click options: **Netlify Drop** (drag the file onto netlify.com/drop),
**Vercel**, or **Cloudflare Pages**.

## What to update as you grow

- **Projects** — the cards live in the `#projects` section of `index.html`. Each card is an
  `<article class="project">`. Copy one, update the title, description, tech chips and GitHub link.
- **Live demo links** — when a project gets a deployed URL, add it as a second link in
  `.project-links` on that card.
- **Availability badge** — search for `Available for opportunities` in the hero to change
  or remove it.
- **Resume** — if you want a "Download CV" button, drop a `resume.pdf` next to
  `index.html` and add:
  `<a class="btn btn-ghost" href="resume.pdf" download>Download CV</a>` in the hero actions.

## Details baked in

- Email: judeomoja16@gmail.com (with a copy-to-clipboard button)
- GitHub: github.com/techwipper
- LinkedIn: linkedin.com/in/jude-omoja-80307727a
- Fully responsive, keyboard accessible, respects `prefers-reduced-motion`
