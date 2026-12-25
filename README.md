# Ren'Py Web Template

Host a Ren'Py game in browser with GitHub Pages.

## 1. Build the web version (Ren'Py)

1. Open project in Ren'Py Launcher.
2. **Build Distributions** -> select **Web** (Ren'Py web build).
3. Build output contains `index.html`, `index.html.symbols`, `renpyweb*.js`, `renpy.data`, `renpy.js`, `renpy.wasm`, `game.zip` (names may vary by Ren'Py version).

## 2. Put the build in this repo

Copy the **contents** of the web build folder into this repo root (same level as this README), so `index.html` is at repo root.

Example:

```text
/index.html
/renpy.wasm
/renpy.data
/game.zip
/...
```

## 3. Push to GitHub

```powershell
git add -A
git commit -m "Add Ren'Py web build"
git push
```

## 4. Enable / confirm GitHub Pages

Repo Settings -> Pages -> Source: **Deploy from a branch** -> Branch: `main` / `(root)`.

Playable URL:

`https://d123d.github.io/renpy-web-template/`

(Replace repo name if you renamed it.)

## Notes

- `.nojekyll` is included (needed so GitHub Pages serves files/folders correctly).
- Ren'Py web builds can be large; first load downloads game data.
- Browser support is best on modern desktop browsers; mobile is limited.
- If you update the game, rebuild Web in Ren'Py, replace files, commit, push.
- For itch.io instead: zip the web build contents and upload as an HTML5 playable project.
