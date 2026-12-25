# Master panel

An interactive map for reading a market scenario from cause to result.

- **Read it:** pick what hit and the backdrop, then walk seven questions down the map.
- **Walk it blind:** get a random case and answer before each floor lights up.
- **Came in the back door?** Mark the results you noticed and narrow down the cause.

It shows direction and order, not size or timing. The weights are judgment, not estimates from data. It's for learning, not trade signals.

## Put it online with GitHub Pages

1. Upload every file in this folder to the top level of a repository.
2. Open **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`, and save.
4. After a minute or two it's live at `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`.

## Files

| File | What it does |
| --- | --- |
| `index.html` | The whole panel |
| `manifest.webmanifest` | Lets it install as an app |
| `sw.js` | Lets it open offline |
| `*.png` | App icons |

There is nothing to build. To change the panel, edit `index.html`.
