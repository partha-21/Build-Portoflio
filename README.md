# Partha Sarathi K | Portfolio

A static portfolio site (one `index.html`, no build step) with four role views.

## Role links
Add the role name after the site URL:

- `https://YOUR-SITE/#frontend`
- `https://YOUR-SITE/#java-developer`
- `https://YOUR-SITE/#web-developer`
- `https://YOUR-SITE/#backend`

No role name opens the Frontend view.

## Deploy on Vercel
1. Push this folder to a GitHub repo (for example `partha-21.github.io` or `portfolio`).
2. Go to vercel.com, choose Add New Project, and import the repo.
3. Framework preset: Other. Leave build command and output directory empty. Deploy.

## Deploy on Netlify
Drag the folder onto app.netlify.com/drop, or connect the GitHub repo.

## Deploy on GitHub Pages
Push to a repo, then Settings > Pages > Deploy from branch > main > / (root).

## Edit
Project, skill and role text lives in the `P` and `R` objects inside the script at the bottom of `index.html`.
Add live demo links in each project's `l` array, for example `["Live demo","https://your-app.vercel.app"]`.
