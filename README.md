# 0x00con

A tiny static site for useful, weird, and slightly haunted scripts.

- `scripts/` the actual scripts, grouped by language (`bash/`, `python/`, `js/`, ...)
- `assets/thumbnails/` drop-in card thumbnails (named after the script id or file name)
- `scripts.json` generated index of every script (title, description, tags, code, ...)
- `index.html`, `style.css`, `app.js` the site (plain HTML/CSS/JS, no framework)
- `build.mjs` scans `scripts/` and bakes `scripts.json`
- `.github/workflows/pages.yml` builds and deploys to GitHub Pages on push

## Adding a script

Fastest way: use the **Submit a script** form on the site. It fills in the metadata header for you and opens GitHub with the file ready to propose as a pull request (no cloning needed).

Prefer to do it by hand? Clone the repo and drop a file in `scripts/<language>/` with a header comment at the top:

```bash
#!/usr/bin/env bash
# @title: Scream
# @description: Runs any command and yells its output in ALL CAPS.
# @tags: fun, prank, terminal
# @thumbnail: assets/thumbnails/scream.png
# @run: ./scream.sh echo "hello world"
# @date: MM/DD/YYYY
```

Use `#` for Bash/Python, `//` for JS/CSS, `--` for Lua/SQL the parser accepts all three.
Only `@title` and `@description` are required; the rest are optional.

Then build and preview:

1. Run `node build.mjs` (regenerates `scripts.json`).
2. Preview with `node build.mjs --serve` and open <http://localhost:4173>.
3. Commit the new script, the thumbnail image (if any) and the updated `scripts.json`, then open a pull request.

That's it search, filters, previews, the modal and the copy button pick it up automatically.

### Thumbnails

Every script can have its own card thumbnail. The **Submit a script** form includes a thumbnail maker with style presets, icon, accent color and an optional image upload. Generated thumbnails are stored inline in the script's `@thumbnail` header so a single pull request ships both the script and its thumbnail.

If you're adding a script manually, there are two ways to get a thumbnail. `build.mjs` checks them in this order:

1. **`@thumbnail` header** in the script file. This wins over everything else. Valid values:
   - a repo-relative image path, e.g. `# @thumbnail: assets/thumbnails/my-script.png` (use `//` for JS/CSS, `--` for Lua/SQL)
   - an `https://` image URL
   - an inline `data:image/...;base64,...` URI (what the Submit form produces)
2. **Auto-pickup from `assets/thumbnails/`** when there's no `@thumbnail` header. Drop an image in `assets/thumbnails/` named after either:
   - the script's id: the path under `scripts/` with non-alphanumeric runs replaced by `-`. For `scripts/bash/my_script.sh` that's `assets/thumbnails/bash-my-script-sh.png`
   - or the script's file base name: `assets/thumbnails/my_script.png`

Supported image extensions: `.svg`, `.png`, `.jpg`, `.jpeg`, `.webp`, `.gif`. Matching is case-insensitive and only looks at the top level of `assets/thumbnails/` (no subfolders, no hidden files). Paths in `@thumbnail` must use one of those image extensions too.

If no thumbnail is found either way, nothing breaks — the card falls back to the little code-preview window. There's no auto-generated fallback image.

## Deploying

Push to `main` (or `master`) and enable **Settings ==> Pages ==> Source: GitHub Actions**.
The workflow runs `node build.mjs` and publishes the folder.

## Commands

| Command | What it does |
| --- | --- |
| `node build.mjs` | Regenerates `scripts.json` from `scripts/` |
| `node build.mjs --serve` | Builds, then serves the site on port 4173 |

## Notes

- "Popular" is ranked by how many times you opened/copied scripts (stored locally in your browser).
- `scripts.json` is a plain static file, so it also works as a tiny raw feed.
- No build dependencies Node 18+ only.
