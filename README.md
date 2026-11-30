# MABADE website starter

This is a self-contained, responsive static website for MABADE Scrap Electronics & Metals Recycling.

## Files
- `index.html` — page content
- `styles.css` — visual design and responsive layout
- `script.js` — mobile navigation and current year

## Preview on a computer
Open `index.html` in a browser.

## Preview on Android with Termux
1. Extract this folder.
2. Open Termux and enter the folder.
3. Start a local preview server (if Python is installed):
   `python -m http.server 8000`
4. Open `http://127.0.0.1:8000` in your phone browser.

## Publish free with GitHub Pages
1. Create/sign in to a GitHub account.
2. Create a new public repository named `mabade-website`.
3. Upload `index.html`, `styles.css`, and `script.js` to the repository's root.
4. In the repository, open **Settings → Pages**.
5. Under Build and deployment, choose **Deploy from a branch**.
6. Select the `main` branch and `/ (root)`, then Save.
7. GitHub will provide the published website address.

A custom `.co.za` domain can be connected later; it is optional.

## Important notes
- The WhatsApp buttons open chats to Charlie and Bra Donny.
- The email button opens an email draft.
- No enquiry form or database is included yet. This first version deliberately avoids a backend and recurring service costs.
- No business address, collection radius, prices, or operating hours have been invented. Add those only after MABADE confirms the details.
- The Google Fonts import is optional. The site falls back to locally available sans-serif fonts if the font service is unavailable.
