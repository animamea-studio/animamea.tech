# animamea.tech

Animamea is an early Cartheur Research practice exploring intuitive hardware for robots and companionship toys. The site focuses on the physical details that help machines feel easier to understand, touch, and live with: sensing, expressive motion, light, responsive surfaces, and practical manufactured parts.

The current site uses Lubos, a bipedal companion study, as its concrete example. Lubos has a screen face, camera-ready head, articulated neck and spine, servo-driven arms, hips, legs, and simple feet. The software described on the site is planned work; it is not presented as released functionality.

Animamea is a research and making space, not a finished product promise. Its guiding question is: how might physical machines pay attention before they act? The project sits alongside the humane-companion direction of `emotive.toys` and shares Cartheur's preference for systems that remain inspectable, repairable, and close to the people who live with them.

## Project structure

This repository contains a small, dependency-free static website:

- `index.html` — page structure, copy, navigation, and image references.
- `assets/styles.css` — layout, typography, colors, responsive behavior, and image presentation.
- `assets/` — hero artwork, Lubos renders, and other image assets.
- `favicon.svg` and `robots.txt` — site metadata and crawler instructions.
- `deploy/` — the systemd timer/service, Nginx server configuration, and update script used by the hosted deployment.

There is no build step or JavaScript application. Changes to the HTML, CSS, or assets can be previewed directly.

## Preview locally

From the repository root, run any static HTTP server, for example:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000> in a browser. Serving the files over HTTP is preferable to opening `index.html` directly because it matches the way the deployed site resolves assets.

## Deployment

The hosted site is served by Nginx from a release directory. The deployment service fetches the `main` branch, archives the fetched revision into a new release, and points the `current` symlink at it. A systemd timer runs that update every 15 minutes; the relevant files are in `deploy/`.

The public site is [animamea.tech](https://animamea.tech). The Lubos project linked from the page is maintained separately at [github.com/animamea-studio/bipedal-robot](https://github.com/animamea-studio/bipedal-robot).
