# Prohor — Portfolio

Personal one-page portfolio of Md. Sybeen Abrar Prohor, software engineer.

It's a static site: plain HTML, CSS and a small vanilla JavaScript file. There's no build step and no dependencies.

## Files

| Path | Purpose |
| --- | --- |
| `index.html` | All page content and section markup |
| `styles.css` | Design tokens (colors, fonts, spacing) at the top, then section styles |
| `main.js` | Progressive enhancement: mobile menu, reveal-on-scroll, active nav link, footer year |
| `favicon.svg` | Favicon |
| `assets/Prohor_Resume.pdf` | Resume linked from the navigation |

The page works with JavaScript turned off. The script only adds polish.

## Run locally

Open `index.html` in a browser, or serve the folder so relative links behave as they will in production:

```sh
# Python 3
python -m http.server 8000
# or Node
npx serve .
```

Then visit http://localhost:8000.

## Editing content

- **Text, roles, projects:** edit `index.html`. Each project is an `<article class="card">` and each role is an `<li class="role">`. Copy one to add another.
- **Colors and fonts:** change the CSS custom properties in `:root` at the top of `styles.css`.
- **Resume:** replace `assets/Prohor_Resume.pdf` and keep the same file name.
- **Source links:** add a link to a project card only when the repository is public and the URL has been checked.

## Deploying

Any static host will serve the folder as-is. You don't need build settings or environment variables.

- **GitHub Pages:** go to Settings → Pages → Deploy from branch → `main` / root.
- **Vercel:** run `vercel` from this folder, or import the repository. Choose framework preset "Other" and leave the build command empty.
- **Netlify:** drag the folder in, or connect the repo with an empty build command and publish directory `.`.
