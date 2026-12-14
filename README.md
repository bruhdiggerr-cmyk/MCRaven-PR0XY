# froxprox

GitHub Pages shows `index.html` (the search page). The proxy (`server.js`) runs on Render.

1. Make a new **public** repo on GitHub. Choose "uploading an existing file" and drag in everything inside this folder.
2. On render.com: New > Blueprint > pick the repo. Wait for it to deploy and copy its address.
3. In GitHub, edit `index.html` and replace `https://YOUR-APP.onrender.com` in the `const PROXY` line with that address. Commit.
4. Repo Settings > Pages > Deploy from a branch > `main`, `/ (root)` > Save.

Your page will be at `https://YOUR-USERNAME.github.io/REPO-NAME/`.

Run locally: `npm start`. Tests: `npm test`.
