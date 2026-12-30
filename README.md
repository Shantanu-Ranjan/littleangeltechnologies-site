# apps.littleangeltechnologies.com

The studio's public site (GitHub Pages, deploys one to three minutes after a push): the game cards, support and privacy pages.

## Store badges (2026-12-29, owner's choice: official badges, no smart links for now)
- `assets/badges/app-store-white.svg` and `app-store-black.svg` come from Apple's marketing tools (toolbox.marketingtools.apple.com); the page is dark, so the white badge is used, 50 px tall, artwork unchanged, linking to the app's `https://apps.apple.com/app/id<APP ID>` page.
- `assets/badges/google-play.png` is Google's generic English badge (play.google.com/intl/en_us/badges). It goes on a card only when that game's Android version is live, linking to `https://play.google.com/store/apps/details?id=<package>`.
- A badge links only to a live listing: Zip & Nap has its App Store badge (id 6842275599); Opposite Lane shows "Coming soon" until release day, then `https://apps.apple.com/app/id6853416499`.
- Bump `style.css?v=N` in all three pages when the stylesheet changes.

## Brand (2026-12-29, the Little Angel Quartz kit)
- Colour: Quartz Purple `#A944F7` (RGB 169, 68, 247) on black. The stylesheet carries it as `--accent` (and `--accent-rgb` for tints); the page background is `#000000`. The kit, the marks and the rules are in `mobile_games/docs/brand.md`; the kit itself lives outside git.
- `assets/brand/duo-wide.svg`: the flat Duo (Knockout and Player One) from `Flat/Transparent/Duo-Wide-Transparent.svg`, the header mark on all three pages (50 x 30 px).
- `assets/brand/knockout.svg` and `favicon-32.png`: the flat skull, the favicon (`Flat/Transparent/Skull-Icon-Transparent.svg`, `Small/Skull-32.png`); `apple-touch-icon.png` is the on-black skull icon at 180 px.
- `assets/brand/og-card.jpg`: the 1200 x 630 link-preview card (the crystal Duo logo centred on black, made from `Crystal/On-Black/Duo-Logo.png`). Every page declares it in its Open Graph and Twitter tags with its own title, description and canonical URL, so a shared link unfurls as a card. A new page gets the same block.
- Store badges keep their own artwork and colours; game screenshots and icons keep the game's palette. Only the studio chrome is purple.

## Phones (2026-12-29)
- Nothing may reach past the screen edge: iPhone Safari lets the page pan sideways when anything does, whatever `overflow-x: hidden` on `body` says. `html` and `body` carry `overflow-x: clip`, the hero glow and tilts shrink under 560 px, and long links wrap. Before pushing a layout change, measure at 360, 375 and 390 px (a same-origin iframe harness that prints `scrollWidth` and lists elements past the edge; see `mobile_games/docs/learnings.md`, 2026-12-29) and look at the live page in the iPhone Simulator.
