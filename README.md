# KytyPS5 Web — a PlayStation 5 emulator in a browser tab

An x86-64 interpreter plus high-level PS5 emulation, compiled to WebAssembly, with a
software GPU: an RDNA shader interpreter and a multithreaded rasteriser. Game files are
read locally in the tab and are never uploaded anywhere.

## Host it

1. **Settings → Pages**.
2. Under **Build and deployment → Source**, choose **GitHub Actions**.
3. Run the workflow **Build and deploy to GitHub Pages** (Actions tab → the workflow →
   *Run workflow*), or push any commit to `main`.
4. When the run finishes, open `https://mccraekaiser48-cell.github.io/kyty-web/`.

No binaries live in this repository. The workflow compiles everything on GitHub's runners:

- `Shubin123/kytyps5_emscripten` — the WebAssembly port (GPL-2.0), built against
- `InoriRus/Kyty` — the upstream emulator (MIT), with Emscripten 7.0.1
- `Shubin123/kytyps5_web` — the browser front end copied into the published site

A build takes roughly five to ten minutes.

## Using it

Press **Select Game Folder** and choose a *decrypted* PS5 game dump: a folder containing
`eboot.bin`, `sce_module/`, `fakelib/`, `Media/` and `sce_sys/param.json`. Retail `.pkg`
files are encrypted with a key held inside the console, so they cannot be opened.

The site loads `coi-serviceworker.js` because threaded WebAssembly needs
`SharedArrayBuffer`, which needs COOP/COEP headers that GitHub Pages cannot send. The
service worker installs them and the page reloads once. It requires HTTPS or localhost.

## What actually runs

Upstream reports **River City Girls** (PPSA04075) playing from boot through its intro,
menus and first stage at about one to two seconds per frame; movies play as black frames
because there is no video decoder.

It will not run GTA VI. That game expects a desktop-class Vulkan 1.3 GPU, and the desktop
emulator's own compatibility report for it stops at the Rockstar logo.

## Licence

GPL-2.0. Built on Kyty by InoriRus (MIT), the AGC layer from KytyPS5 (GPL-2.0) and
`bcdec` by Sergii Kudlai (MIT). The port and the front end are Shubin123's work; this
repository only rebuilds and hosts them.
