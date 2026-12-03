# RestroPOS website

The promotional site for RestroPOS: one static page (`index.html`), no build step.
Made by Biswajit Singh.

## Publish on GitHub Pages

1. Create a public repository (for example `restropos-website`) and push this folder to its `main` branch.
2. In the repository: **Settings › Pages** › Source **Deploy from a branch** › `main` / `(root)` › **Save**.
3. After a minute the site is live at `https://<your-username>.github.io/<repository>/`.

## Your links

At the top of the script in `index.html`, set:

```js
const LINKS = {
  RELEASES_URL: "https://github.com/chiku780/restropos/releases/latest", // Android .apk and desktop installers
  SOURCE_URL: "https://github.com/chiku780/restropos",
  WEB_PANEL_URL: "https://<your-website>.onrender.com",              // the RestroPOS web panel on Render
};
```
