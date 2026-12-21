# JejakOrder web app

Files: index.html, manifest.webmanifest, icon*.png, icon.svg, apple-touch-icon.png (and Code.gs for option B).
The app reads the "JejakOrder Database" sheet live every time it opens (or on "Muat ulang").
The sheet must stay shared as "Anyone with the link: Viewer".

## Live app
https://spvgudangptkpi-blip.github.io/jejakorder/ (GitHub Pages from the main branch). Open it on the phone, then "Add to Home screen".

## Fallback: Google Apps Script
If the app shows "Gagal memuat data": in the sheet open Extensions > Apps Script, paste Code.gs, add an HTML file named "index" with all of index.html, then Deploy > New deployment > Web app (Execute as: Me, Who has access: Anyone).

## Status rules
Only the "SO Db" sheet is read. Status comes from column N ("Update Proses"):
- Blank: Menunggu diproses
- Terproses: Terproses
- "Tutup SO: <reason>" / "Tutup Inv: <reason>": shown as Tutup SO / Tutup Inv in red, with the reason in the card
- Anything else: shown as written (in progress)

Search by Customer or No SO. Other columns used: A SO No, B SO Date, C Total (shown on the card), D Cust, G Item, I Created.
