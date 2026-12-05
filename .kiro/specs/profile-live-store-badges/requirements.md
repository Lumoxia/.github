# Requirements: live App Store and Google Play badges on the org profile

Source: GitHub issue [Lumoxia/.github#4](https://github.com/Lumoxia/.github/issues/4). Artifact: `profile/README.md`. Phase 1 of the spec workflow; no design or tasks yet.

## Verified facts (checked 2026-12-05)

- App Store listing `https://apps.apple.com/us/app/royal-game-of-ur-world-ed/id6829337933` answers 200, title "Royal Game of Ur (World Ed.) App - App Store".
- Google Play listing `https://play.google.com/store/apps/details?id=art.lumoxia.royalgameofur` answers 200, title "The Royal Game of Ur - Apps on Google Play".
- The two titles differ ("World Ed." on Apple only). Wording on the profile must name the game as "The Royal Game of Ur", matching the website and Google Play.
- lumoxia.art answers 200 (GitHub Pages). Its markup shows the Apple badge `assets/badges/app-store/en.svg` (120 x 40, aria-label "Download The Royal Game of Ur on the App Store") followed by Google's badge `assets/badges/google-play/en.png` (aria-label "Get The Royal Game of Ur on Google Play"). Both open in a new tab with `rel="noopener"`.
- The website's badge notes (`lumoxia-web/assets/badges/README.md`): Apple badge is SVG from Apple Marketing Tools, "used exactly as Apple distributes them", minimum height 40 px, clear space a quarter of the badge height. Google badge is PNG 646 x 250 from the Partner Marketing Hub, with transparent margins (41 px on every side for `en`), displayed so the visible badge is about 40 px high. Neither may be redrawn, recoloured, cropped or given effects.
- Apple's toolbox serves the English black badge as SVG (`image/svg+xml`) or as a zip when asked for `format=png`; the zip contents were not inspected. Google serves `en_badge_web_generic.png` directly (200, `image/png`).
- `profile/README.md` today: line 10 is the shields.io "coming soon" badge (`logo=apple`, brown `5a3b22`); line 26 is the blockquote "Coming soon to iPhone and iPad. It is not in the App Store yet."
- The existing README is in a solo-studio voice ("Lumoxia is an indie studio", no "we").
- Existing rule (Camo): README images must be PNG, not SVG, and referenced by relative path. shields.io badges proxy reliably.
- Not touched by this issue but noticed: line 24 says "Nine languages" while the website now offers more. That is stale text, left to its own issue (see Out of scope).

## User stories

1. As a visitor on the Lumoxia org page, I want a working App Store badge, so that I can install the iPhone or iPad app in one tap.
2. As an Android visitor, I want a working Google Play badge, so that I can install the app on my phone.
3. As a visitor, I want the page to say plainly where the game is available, so that I am not told it is "coming soon" when it is live.
4. As the studio owner, I want the badges to look like the ones on [Lumoxia.Art](https://lumoxia.art), so that the profile and the website agree.
5. As the studio owner, I want the page to keep its solo-studio voice, so that nothing reads as a team.

## Acceptance criteria (EARS)

1. The README shall contain an App Store badge that links to `https://apps.apple.com/us/app/royal-game-of-ur-world-ed/id6829337933`.
2. The README shall contain a Google Play badge that links to `https://play.google.com/store/apps/details?id=art.lumoxia.royalgameofur`.
3. When the page is viewed logged out on github.com/Lumoxia, the system shall render both badge images, and each badge shall open its store listing.
4. The README shall not contain the strings "coming soon", "Coming soon" or "not in the App Store yet".
5. The shields.io "The Royal Game of Ur - coming soon" badge (line 10) shall be removed.
6. The blockquote "Coming soon to iPhone and iPad..." (line 26) shall be replaced by one availability line that names iPhone, iPad and Android.
7. Where a badge is an image committed to the repo, the file shall be a PNG under `profile/` and the README shall reference it by relative path (`./...`), not by absolute URL.
8. Each badge image shall have meaningful alt text naming the store (for example "Download on the App Store", "Get it on Google Play").
9. The badges shall keep the Website badge (line 9) in the centred header block, and the header shall stay valid HTML inside the `<div align="center">`.
10. Where the official badges are used, they shall be displayed unmodified (no recolour, crop, stretch or effects), at a height of at least 40 px for Apple and at least equal to Apple's for Google, with each badge's own clear space respected.
11. If the Apple badge is not available as an unmodified PNG, the system shall fall back to the approach chosen in Decision 1 (not to a redrawn image).
12. The availability line and any surrounding prose shall use the solo-studio voice: no "we", "our", "team"; the brand in marketing text shall be written "Lumoxia.Art".
13. Where the availability line contains a link, the link shall sit on descriptive text, not on a bare URL.
14. The change shall touch only the README lines listed under "Shared artifact" plus the committed badge image files.

## Decisions

### D1. Badge approach (recommended: A)

- **A. Official store badge PNGs committed to `profile/` (recommended).** Google's PNG downloaded as-is. Apple's badge needs a PNG: either the PNG inside Apple's toolbox zip (to be inspected in design) or a rasterisation of Apple's SVG at high resolution without altering the artwork. Matches the website and the stores' brand rules, and is Camo-safe because the files are PNG and relative.
- B. shields.io badges (`for-the-badge`, brown `5a3b22`, `logo=apple` and `logo=googleplay`). Same family as the existing Website badge and zero files, but they are not the official badges, so they do not satisfy the stores' badge rules, and the site shows official ones.
- C. Mixed: official Google PNG, shields.io for Apple. Rejected for inconsistency in size and style.

Consequence of A: two (or more) binary files in `profile/` and a rasterisation step for Apple; Apple's guideline against altering the badge must be checked for the PNG route. If the design finds Apple's PNG unobtainable without redrawing, fall back to B for both so the pair stays consistent.

### D2. Which locale and colour (recommended: English, black)

- **English badges, Apple black variant (recommended).** The org page is a single English page; matches the site's `en` files.
- Localised variants: not possible on a single README.

### D3. Link targets (recommended: the two URLs in the issue, as given)

- **Use the issue URLs verbatim (recommended).** `us` storefront for Apple (Apple redirects other storefronts), `id=art.lumoxia.royalgameofur` for Google.
- Alternative: Apple link without the `/us/` storefront segment so it resolves to the visitor's country. Not chosen: the site uses the `/us/` form, and consistency with the site is easier to keep correct.

### D4. Badge size and layout (recommended: one centred row, matching heights)

- **Both badges in the existing centred header, on one row, after the Website badge (recommended).** Use `<a><img height=...></a>` HTML (Markdown cannot set height). Apple at 40 px high; Google at the height that makes its visible badge about 40 px (the site uses 60 px for `en` because of the transparent margin).
- Alternative: a separate "Get the app" row under the description. Not chosen: it would move the badges away from the first screen.

### D5. Availability wording (recommended)

- **"Available now on iPhone, iPad and Android."** replacing the blockquote; plain, no marketing, no "we". Optionally with descriptive links: "[App Store](...)" and "[Google Play](...)".
- Alternative: "The Royal Game of Ur is on the App Store and Google Play." Longer; repeats the title already in the heading above.

### D6. Where the availability line lives (recommended: same place as the old blockquote)

- **Keep it at line 26, after the feature list, as a plain line or blockquote (recommended).** Minimal diff, keeps the section structure.
- Alternative: remove the line and rely on the badges alone. Rejected: the issue asks for the line, and it is also text for screen readers and search.

### D7. Brand spelling (recommended: only where the line is marketing prose)

- **Write "Lumoxia.Art" in the new availability line if the brand is named there; leave "Lumoxia" in the title and existing prose (recommended).** Changing the heading or the About section is a wider copy change.
- Alternative: rewrite every "Lumoxia" on the page to "Lumoxia.Art". Out of scope.

## Open questions (with recommended answers)

1. Does Apple allow the badge as a PNG derived from its SVG? Recommended: use the PNG shipped in Apple's own toolbox download if it exists; the design phase inspects the zip. If it does not, rasterise unmodified and record the source in a short note.
2. Should the badge files get a source note like the website's `assets/badges/README.md`? Recommended: yes, a short comment in the PR description (source URL, fetch date), not a new README in `profile/`.
3. Should the dark-mode appearance be handled? Recommended: no. Apple's black badge and Google's badge both work on light and dark GitHub backgrounds (Google's PNG is transparent around a black badge).
4. Should the trademark line from the website footer be added? Recommended: no; the profile has no footer trademark text and the stores' guidelines do not require one on the badge itself. Revisit if the integrator adds a footer.
5. Should the header's existing alt text on the old badge be reused? Recommended: no, delete it with the badge.
6. Should I verify "done" against the live page? Recommended: yes, logged out, after merge, as the issue states.

## Shared artifact: `profile/README.md`

Other specs (#5, #6) also edit this file. This issue touches only:

| Lines (current numbering) | Change |
|---|---|
| 9 | Website badge: untouched; stays first in the header block |
| 10 | Remove the shields.io "coming soon" badge; add the App Store and Google Play badges here (inside the `<div align="center">` block, lines 1-12) |
| 11 | Blank line before `</div>`: keep |
| 26 | Replace the "Coming soon to iPhone and iPad..." blockquote with the availability line |

Not touched: line 3 (logo), 5-7 (title and tagline), 16-24 (intro and feature list, including the "Nine languages" bullet), 28-34 (Approach), 36-38 (About), 40-44 (Links), 46-50 (footer).

Other files added: the committed badge PNGs under `profile/` (names fixed in design, for example `profile/badge-app-store-v2.png` and `profile/badge-google-play-v2.png`). No other file is edited.

Merge hints for the integrator: this issue replaces line 10 and line 26 as whole lines, so a conflict is likely only if #5 or #6 also changes the header block or the blockquote. If another issue adds to the header (for example a Patreon or language badge), keep the order Website, App Store, Google Play.

## Out of scope

- Updating "Nine languages" (line 24) or any other feature claim.
- Rewriting the intro, Approach, About or Links sections, and renaming "Lumoxia" to "Lumoxia.Art" outside the new availability line.
- Changing the org avatar, the logo, or the Patreon link.
- Localised badges, per-country storefront links, or QR codes.
- Editing the website or its badge assets.
- Download counters, ratings or review badges.
- Any commit, push, branch, PR or GitHub comment in this phase.
