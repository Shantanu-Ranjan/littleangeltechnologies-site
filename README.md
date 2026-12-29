# apps.littleangeltechnologies.com

The studio's public site (GitHub Pages, deploys one to three minutes after a push): the game cards, support and privacy pages.

## Store badges (2026-12-29, owner's choice: official badges, no smart links for now)
- `assets/badges/app-store-white.svg` and `app-store-black.svg` come from Apple's marketing tools (toolbox.marketingtools.apple.com); the page is dark, so the white badge is used, 50 px tall, artwork unchanged, linking to the app's `https://apps.apple.com/app/id<APP ID>` page.
- `assets/badges/google-play.png` is Google's generic English badge (play.google.com/intl/en_us/badges). It goes on a card only when that game's Android version is live, linking to `https://play.google.com/store/apps/details?id=<package>`.
- A badge links only to a live listing: Zip & Nap has its App Store badge (id 6842275599); Opposite Lane shows "Coming soon" until release day, then `https://apps.apple.com/app/id6853416499`.
- Bump `style.css?v=N` in all three pages when the stylesheet changes.
