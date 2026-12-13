# Dart & Flutter Beginner Docs

Learning documentation for Dart and Flutter with **67 modules**, from the Beginner Track (Dart, Flutter, HTTP/API, GetX) through the Intermediate Track (responsive layout and animation) to the Advanced Track (Firebase and Supabase). The site uses **VitePress**.

## Running locally

```bash
npm install
npm run docs:dev
```

VitePress starts a local server and updates pages as the Markdown source changes.

## Production build

```bash
npm run docs:build
npm run docs:preview
```

The VitePress source lives in `site/`; the static build output lives in `docs/`.

## Manual deploy to GitHub Pages

The documentation is deployed manually from a local machine, and everything lives on the `main` branch. The `site/` folder holds the VitePress source, while the `docs/` folder holds ready-to-serve HTML.

Do this once: open **GitHub → repository → Settings → Pages**, choose **Deploy from a branch**, then select the `main` branch and the `/docs` folder.

Whenever the material changes:

```bash
npm run docs:deploy
```

That command builds with the `/flutter-web-docs/` base URL into the `docs/` folder. After that, commit and push the source changes and the build output as usual:

```bash
git add site docs
git commit -m "Update documentation"
git push origin main
```

GitHub Pages publishes the `docs/` folder from the `main` branch; there is no separate workflow or deployment branch.

## Material sources

- `assets/app.js` — metadata, explanations, exercises, and snippets for the 48 Beginner Track modules.
- `assets/code-data.js` — 218 source code snapshots and 92 package links for the Beginner Track.
- `assets/intermediate-data.js` — 19 Intermediate/Advanced Track modules, 173 source snapshots, and 48 package links from the intermediate exercise folder.
- `tools/build-vitepress-content.mjs` — turns all material sources into Markdown pages and the VitePress sidebar.
- `site/guide/` — generated pages ready to be searched, navigated, and rendered by VitePress.

Run this when metadata or source snapshots change:

```bash
npm run docs:generate
```

## Reloading intermediate material

The Intermediate and Advanced Track snapshots come from `/home/nabil/Documents/flutter-intermediete`. If that folder changes, regenerate the snapshots, then build the documentation:

```bash
npm run docs:import-intermediate
npm run docs:build
```

## Reloading source from the exercise folder

If the original Flutter module folder is available, regenerate the source snapshots first:

```bash
python3 tools/generate_code_data.py /path/ke/flutter_beginner_lesson
npm run docs:build
```

The generator includes Dart source, data assets, `pubspec.yaml`, and relevant Android/iOS/native configuration files. Build output folders and `.dart_tool` are deliberately excluded.
