# Plants vs. Zombies RH — WebGL
A webport of Plants vs Zombies Fusion (RH). Not translated, still in chinese. sadness for those of you who can't read. not done yet.

A single-file web player for the recovered **Plants vs. Zombies RH** Unity WebGL build.

Download **[index.html](https://raw.githubusercontent.com/hothost59/pvz-webgl/main/index.html)** and open it in a browser, or use the copy in this repository. Press **Play**; the game assets in `Build/` are streamed in ~15 MB chunks and assembled in the browser.

## How it works

- `index.html` is fully self-contained: UI, styles, favicon, and the Unity loader are inlined.
- The large Unity files live in `Build/` and are split so every file stays under jsDelivr's 20 MB per-file limit:
  - `devbuild1.data.part00` … `part38` (571,331,000 bytes total)
  - `devbuild1.wasm.part00` … `part02` (37,970,610 bytes total)
  - `devbuild1.framework.js` and `devbuild1.loader.js`
- At runtime the player fetches the chunks and builds `Blob` URLs for Unity's `dataUrl` / `codeUrl` / `frameworkUrl`.
- Assets are fetched from **jsDelivr** (`cdn.jsdelivr.net/gh/...`) with automatic fallback to **raw.githubusercontent.com**.

The first launch downloads ~610 MB. jsDelivr caches versioned files for a year, so repeat visits are much faster.

## URL options

Append a query string to `index.html`:

| Option | Effect |
| --- | --- |
| `?cdn=raw` | Use `raw.githubusercontent.com` only (skip jsDelivr) |
| `?cdn=local` | Load from `./Build/` (for local development) |

## Rebuilding the chunks

The chunks are exact byte-for-byte splits (15,000,000 bytes each). Reassemble with:

```sh
cat Build/devbuild1.data.part* > devbuild1.data
cat Build/devbuild1.wasm.part* > devbuild1.wasm
```

## Notes

- Unity WebGL requires a modern browser with WebGL 2 (Chrome, Edge, Firefox, Safari 15+).
- Progress/saves are kept in the browser's IndexedDB for this site.
- This repository only hosts the playable build; it is not affiliated with PopCap, EA, or Unity.
