# Pokémon Battle Arena — Hosted Visual Test v0.7

Isolated visual prototype to test two animated Pokémon Champions GLB models.

## Deploy with GitHub Pages
1. Create a repository named `pokemon-battle-arena-visual-test`.
2. Upload `index.html`, `README.md`, `.nojekyll`, and `.github/workflows/pages.yml` to the repository root.
3. In repository Settings → Pages, choose **GitHub Actions** as the source.
4. The workflow deploys on pushes to `main`.

Expected site address:
`https://<your-github-username>.github.io/pokemon-battle-arena-visual-test/`

GitHub Pages sites are public. This prototype contains no personal or confidential information.

## Model delivery caveat
The HTML loads GLB files from Nostalgia64's archive CDN. HTTPS hosting removes the local `content://` page origin issue, but the archive CDN must also permit cross-origin requests. If it blocks CORS, we will need an alternative model delivery method.

## Sources
- https://www.nostalgia64.com/assets/pokemon-champions/models/pikachu/
- https://www.nostalgia64.com/assets/pokemon-champions/models/charizard/
- https://threejs.org/
- https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

This repository is separate from the game engine, AI and simulation code.
