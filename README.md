# FluffyTail Apps website

Everything in this folder is uploaded as-is to the GitHub repository **`fluffytailapps.github.io`**
(in the GitHub organization `fluffytailapps`), which GitHub Pages publishes at
**https://fluffytailapps.github.io**. This folder is the one place for the website of **all** FluffyTail apps
(it used to live inside the ListFox project as `ListApp/website`).

| File | Published at | Purpose |
|---|---|---|
| `index.html` | https://fluffytailapps.github.io/ | Studio start page: one card per app (enter as "Website" in the Play Console of any app) |
| `assets/site.css` | …/assets/site.css | The shared design for all pages (orange, light/dark) |
| `app-ads.txt` | https://fluffytailapps.github.io/app-ads.txt | IAB app-ads.txt: AdMob checks it at the domain root. **One file covers all FluffyTail apps** (same publisher ID) |
| `listfox/index.html` | …/listfox/ | ListFox page |
| `listfox/privacy-policy.html` | …/listfox/privacy-policy.html | ListFox privacy policy (Play Console + AdMob consent message). **Address must not change** |
| `listfox/terms.html` | …/listfox/terms.html | ListFox terms of service. **Address must not change** |
| `timefox/index.html` | …/timefox/ | TimeFox page |
| `timefox/privacy-policy.html` | …/timefox/privacy-policy.html | TimeFox privacy policy (linked from the app's About) |
| `timefox/terms.html` | …/timefox/terms.html | TimeFox terms of service (linked from the app's About) |
| `lyricsfox/index.html` | …/lyricsfox/ | LyricsFox page (logo and screenshots still to come) |
| `lyricsfox/privacy-policy.html` | …/lyricsfox/privacy-policy.html | LyricsFox privacy policy (Play Console + AdMob consent message). **Address must not change** |
| `lyricsfox/terms.html` | …/lyricsfox/terms.html | LyricsFox terms of service |
| `images/` | …/images/… | Logos, favicon and screenshots (`<app>-…` file names) |
| `.nojekyll` | – | Tells GitHub Pages to publish files unchanged |

## Adding a new app
1. Make a folder named like the app in lowercase (e.g. `newfox/`), copy `timefox/index.html`,
   `privacy-policy.html` and `terms.html` into it and change the texts.
2. Put its logo and screenshots into `images/` as `newfox-logo.png`, `newfox-….jpg`.
3. On the start page `index.html`, copy one `<a class="app-card">` block and adapt it; add the app to the
   nav links and the footer (privacy + terms).
4. `app-ads.txt` stays as it is.

## When an app goes live on Google Play
Replace its "Coming soon to Google Play" with a link to
`https://play.google.com/store/apps/details?id=com.fluffytailapps.<app>` (Google's official "Get it on Google Play"
badge may be used, following Google's badge guidelines).

## Screenshots
Each app page shows three phone screenshots (`.shots` block), 420 × 601 JPG, cut from the store screenshots
(`images/<app>-….jpg`).
