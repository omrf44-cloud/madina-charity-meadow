# جمعية المدينة الخيرية بالطود | نسخة معاينة

Arabic RTL preview for the Al-Madina Charity Association website. The lavender meadow, layered canvas animation and vector illustrations come from **Lilac Meadow Landing**, written by Kedhareswer Naidu (https://kedhar.pages.dev), supplied under the MIT license. See LICENSES.txt for the template and bundled font notices.

## Run and build

- Node.js 22+, `npm ci`, then `npm run dev`.
- `npm run build` type-checks and writes `dist/index.html`, a standalone page ready for GitHub Pages, including the styles, script, and fonts. Put this file at the root of the Pages source branch.
- `npx playwright install chromium` and `OUT_DIR=/tmp node test.mjs` run the checks and take screenshots. Set `PREVIEW_URL` to the exact Pages URL to test the live website.
- `src/main.tsx` holds the Arabic content and contacts; `src/Meadow.tsx` is the adapted template; `src/app.css` holds RTL adjustments.

## What is still illustrative

The sparkle is a template mark, not the official logo. Illustrations are rendered by the template and are not association photos. The band of icons describes areas of work, not sponsors. Calculator amounts (250 EGP per food box, 500 EGP per month of sponsorship, 500 EGP initial input) are mock figures for planning: no actual prices, commitment, or donations. There is no transfer, form backend, donation tracking, or receipt system. The FAQ tells donors to confirm methods and receipts with the association. The browser saves only a chosen light/dark theme locally. No third-party trackers or form data.
