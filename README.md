# Personal site

Static site: `index.html` and `style.css`. No JavaScript, no build step, no external fonts.

Preview locally:

    python3 -m http.server 4178

Publish: push to the `main` branch with GitHub Pages set to serve from the root.

Common edits:
- Colors: the variables at the top of `style.css` (the favicon color is set in `index.html`).
- New project: copy an `<li>` in the Work list and update its number.
- LinkedIn link: uncomment it in the Contact section of `index.html`.

`personal/index.html` sends visitors from the old `/personal/` address to the root address. It works after this repository has the name `diego2diego30.github.io`.
