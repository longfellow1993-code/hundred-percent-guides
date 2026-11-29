# Hundred Percent guide packs

Cloud-hosted guide data for the Hundred Percent app. Each folder under `packs/` holds one game's guide
(`pack.json`), its map data and tiles where there is a map, and a `files.json` list used by the app's Download button.

## Publish on GitHub Pages
1. On github.com create a new public repository, for example `hundred-percent-guides`.
2. Upload everything in this folder to it (drag the contents into the repo page, or use git push).
3. Repository Settings, Pages, Source: Deploy from a branch, Branch: main, folder: / (root). Save.
4. After a minute your packs are at `https://YOUR-USERNAME.github.io/hundred-percent-guides/packs/gta6/pack.json`.
   Open that link to check it loads.
5. Tell the developer your pack base URL: `https://YOUR-USERNAME.github.io/hundred-percent-guides/packs`.
   The app is built with it (`VITE_PACK_BASE`).

GitHub Pages allows cross-origin requests, which the Android app needs. Free repositories have a 1 GB site limit and
100 GB per month of bandwidth; these packs total about 20 MB.

## Updating a guide
Edit the content in the app project, run `npm run build:packs`, copy the new `packs/` folder here and push.
Players who downloaded a guide can tap Remove and Download again to get the new copy.

Fan project. Map data credits: Open GTA 6 Map (CC BY 4.0), jeanropke's RDOMap and RDR2 Collectors Map (Unlicense).
No game files or official artwork are included.
