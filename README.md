# NAV tracker

A static page that shows the latest NAV, daily change and NAV history for your mutual funds. There is nothing to build and no keys to set.

## Deploy on Vercel

**From your computer (needs Node.js):** open a terminal in this folder and run

    npx vercel --prod

Sign in when asked and accept the defaults.

**From GitHub:** put these files at the top level of a private repository. In Vercel, choose Add New > Project, import the repository, leave Framework Preset as "Other", and deploy.

## Put it on your phone

- iPhone: open the address in Safari, then Share > Add to Home Screen.
- Android: open it in Chrome, then menu > Add to Home screen.

## Good to know

- NAVs come from AMFI through mfapi.in, a free public service. `vercel.json` relays `/mf` to it, so opening `index.html` straight from a folder uses the direct address instead.
- Funds you add, remove or rematch are saved in that phone's browser only.
- To change the starting list for every device, edit the `START` list in `index.html` and redeploy. A device that has already opened the page keeps its saved list.
- Anyone with the address can open the page and see the fund names. It holds no units or amounts, and it asks search engines not to list it.
