# Risk Assessment Laboratory

Interactive research tool: an experimental, simplified reconstruction of a ViPER-style violence risk score, using entirely fictional prisoners. It is not the real ViPER and says so on every page.

Single static file, no build step, no dependencies, no backend, no cookies, no data collection.

## Run locally
Open `index.html` in any browser.

## Deploy on GitHub Pages
1. Create a repository on GitHub and upload `index.html` and `README.md` to the root of the `main` branch.
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, set Source to **Deploy from a branch**, choose `main` and `/ (root)`, then Save.
4. After a minute the site is live at `https://<username>.github.io/<repository>/`.

## Reset
The in-page "Reset experiment" button restores the initial state. Reloading the page does the same, since nothing is stored.
