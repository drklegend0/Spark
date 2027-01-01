# Spark — Web version

Spark (drawing + frame-by-frame animation) running in the browser.
Same C++ / SDL3 codebase as the Android app, compiled to WebAssembly
with Emscripten. Single-threaded build, so it works on GitHub Pages
(which cannot send COOP/COEP headers).

## Deploy on GitHub Pages

1. Create a GitHub repository (for example `spark`) and push **the
   contents of this folder** to the `main` branch:

   ```sh
   git init
   git add .
   git commit -m "Spark web"
   git branch -M main
   git remote add origin https://github.com/<your-username>/spark.git
   git push -u origin main
   ```

2. On GitHub open the repo → **Settings → Pages**.
3. Under **Build and deployment → Source**, choose
   **Deploy from a branch**, branch **`main`**, folder **`/ (root)`**,
   then **Save**.
4. Wait a minute, then open `https://<your-username>.github.io/spark/`.

The `.nojekyll` file in this folder tells GitHub Pages to serve the
files as-is (required so nothing gets processed or skipped).

### Custom domain (optional)

Add a file named `CNAME` in this folder containing only your domain,
for example:

```
spark.example.com
```

Then point that domain's DNS at GitHub Pages (a `CNAME` record to
`<your-username>.github.io`) and set the domain under
Settings → Pages → Custom domain. No CNAME file is included by
default, so the site works on the plain `github.io` address.

## How saving works on the web

- Projects, preferences and plugins are stored in your browser
  (IndexedDB) and are still there when you come back.
- **Save** inside Spark also downloads the `.spark` file to your
  computer, so you always have a real file copy.
- PNG / GIF / strip / timelapse exports download the same way.
- To open an existing file, click **⬆ Open file** (bottom right),
  pick a `.spark` project (or `.lua` plugin / `.sparkbrush`), then
  open it from **File > Open** inside Spark.
- Clearing the browser's site data deletes the in-browser copies —
  keep the downloaded `.spark` files as your backup.

## Notes / limits on the web

- Pen pressure works with drawing tablets and styluses that report
  pressure to the browser (Pointer Events).
- Touch gestures (pinch zoom, two-finger undo, rotate) work on
  touchscreens.
- Timelapse export is GIF on the web (MP4 encoding is Android-only).
- Very large canvases are limited by browser memory.
- Lua plugins are the same `.lua` files as on Android/desktop.

## Rebuilding

From `cpp/` with the Emscripten SDK activated:

```sh
emcmake cmake -S . -B build-web -DCMAKE_BUILD_TYPE=Release
cmake --build build-web -j4
cp build-web/spark.js build-web/spark.wasm build-web/spark.data ../web-pages/
```
