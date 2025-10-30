# Spirit Box — EMF & EVP (Halloween Edition)

Böngészőben futó, rendezvényre optimalizált „EMF/Spirit Box” élményapp. Android + Chrome alatt valós magnetométer-olvasással (ha támogatott), minden más platformon élményfókuszú fallback módokkal (mozgatás + zaj + szóbank).

> Figyelmeztetés: ez szórakoztató eszköz, nem hiteles műszer.

## Fő funkciók
- EMF kijelzés (µT), LED-bar és gauge animáció
- „Radio sweep” hang Web Audio API-val
- EVP felvétel és letöltés (.webm)
- Szóbank üzenetek, eseménynapló
- PWA: offline cache, kezdőképernyőre telepíthető

## Fejlesztői jegyzet
- Valódi magnetométer csak HTTPS + támogatott böngésző esetén (jellemzően Android/Chrome). iOS-en nem várható.

## Gyors indítás lokálisan
1. Bármely statikus szerverrel futtatható. Például Python 3-mal:
   ```bash
   cd spiritbox-web
   python -m http.server 5173
   ```
2. Nyisd meg: http://localhost:5173

## Deploy GitHub Pages-re
1. Új repository: **spiritbox-web**.
2. A projekt gyökérfájljait pushold fel (index.html, sw.js, manifest, icons, stb.).
3. GitHub repo Settings → Pages → Branch: `main` és `/ (root)`.
4. A Pages URL-re látogatva működni fog (HTTPS).

## Deploy Vercelre
1. Importáld a repo-t Vercelbe (New Project → Import GitHub repo).
2. Framework: **Other** (statikus site), build parancs üres, output directory: `/`.
3. Deploy. A Vercel preview/production domain HTTPS, a szenzor/mikrofon kérések működni fognak.

## Fájlok
- `index.html` — a teljes app egy fájlban
- `sw.js` — egyszerű service worker cache
- `manifest.webmanifest` — PWA metaadatok
- `icons/` — 192 és 512 px ikonok
- `vercel.json` — opcionális static beállítások
- `LICENSE` — MIT

## Jogok
MIT License
