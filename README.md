# garageclubgames.ru

Static site of GarageClub Games. Plain HTML and CSS, no build step, no JavaScript (except `chompbook/oauth/openrouter/`), fonts self-hosted.

Deploy: Cloudflare Pages, connect this repo, branch `main`, build command empty, output directory `/`.

- `index.html`, `kittangle/`, `chompbook/`: home and game pages
- `_redirects`: old /arrowcats/ URLs → /kittangle/ (Cloudflare Pages)
- `legal/`, `privacy/`, `credits/`, `kittangle/{privacy,terms,delete-data,ads}/`: documents
- `chompbook/{privacy,terms,delete-data}/` and `chompbook/ru/…`: Chompbook documents, linked from Google Play, RuStore and the app
- `chompbook/oauth/openrouter/`: OpenRouter sign-in return page of the app. Do not move or delete it: the app has this address built in
- `app-ads.txt`: add the AdMob publisher line here
- `img/`: pixel art (AI generated, processed; keep the generation log in the game repo)
- `style.css`, `fonts/`: Press Start 2P and Space Grotesk (SIL OFL)
