# Ozymora — website

Static site for the Ozymora channel: ancient Egypt documentaries.

- `index.html` — home
- `articles/` — one page per article, plus the archive (`articles/index.html`)
- `about.html`, `404.html`
- `style.css`, `img/`

Plain HTML and CSS, no build step. Published with GitHub Pages from this
repository, so every internal link carries the `/ozymora` prefix. If the site
moves to its own domain, change `BASE` and `PREFIX` in the generator and rebuild.

Each article is the written companion to a film on the channel, and links to it.
