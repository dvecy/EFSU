# EFSU

Website for the Economics & Finance Student Union at IES FSV, Charles University, Prague.

Static site in `dist/` — deployed to GitHub Pages on every push to `main`.

## Adding team photos

Put photos in `dist/assets/team/`, then in `dist/index.html` replace each
`<div class="photo-placeholder">…</div>` with
`<img src="assets/team/name.jpg" alt="Full name" />` and update the name and role.
Portrait (4:5) images work best.
