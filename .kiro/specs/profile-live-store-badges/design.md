# Design: live App Store and Google Play badges on the org profile

Phase 2 of the spec workflow for [Lumoxia/.github#4](https://github.com/Lumoxia/.github/issues/4). Follows the approved `requirements.md` (decisions D1 to D7, criteria 1 to 14). No tasks yet. Facts below were checked on 2026-12-05.

## 1. Approach

Decision D1-A: official store badges, committed as PNG files next to `profile/README.md` and referenced by relative path. The header block keeps the Website badge (shields.io) and gains one row holding the two store badges, replacing the "coming soon" shields.io badge. The blockquote on line 26 becomes one availability line with descriptive links.

Two new binary files, two README edits, nothing else.

## 2. Asset sourcing

| File to add | Source | How |
|---|---|---|
| `profile/badge-google-play-v2.png` | `https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png` | Download, commit unchanged. 646 x 250 px PNG. Checked: byte-identical (sha256 `f72611e2...59934849`) to `lumoxia-web/assets/badges/google-play/en.png`, which the live site uses. |
| `profile/badge-app-store-v2.png` | Apple Marketing Tools, `https://toolbox.marketingtools.apple.com/api/v2/badges/download-on-the-app-store/black/en-us/download`, file `black.svg` | Apple ships only SVG. Checked: the toolbox zip (also with `?format=png`) holds four SVGs and no PNG, and the older `tools.applemediaservices.com` endpoint also answers `image/svg+xml`. `black.svg` is byte-identical to `lumoxia-web/assets/badges/app-store/en.svg`. So the PNG is a straight rasterisation of that file, see below. |

What `lumoxia-web` already commits under `assets/badges/` (read from the local repo): `app-store/<code>.svg` (Apple's files as distributed, 13 languages, English fallback for Arabic and Hindi), `google-play/<code>.png` (15 languages), and a `README.md` of source URLs, fetch dates and rules. The profile reuses only the two `en` files; it does not copy the other languages or the README.

### Rasterising the Apple badge

- Render `black.svg` (viewBox 119.66 x 40) at 4x, to 479 x 160 px, RGBA with a transparent background, no scaling filters beyond the renderer's own, no crop, no recolour, no effects. 4x keeps the badge sharp on 2x displays when shown at 40 px high.
- Tool: a throwaway Swift script using NSImage and ImageIO (the route that already worked on this Mac for `mark.png`; `rsvg-convert`, ImageMagick and Inkscape are not installed). The script is kept outside the repo and is not committed.
- Check the result: file is `PNG image data, 479 x 160`, has an alpha channel, and when opened shows the unmodified black badge with its grey outline.
- Risk (carried to Open question 1 below): Apple's guidelines say not to alter the badge. A faithful rasterisation of Apple's own file changes the format, not the artwork, but Apple publishes no PNG, so this is an interpretation and the owner should accept it. Fallback in section 8.

### Licensing and brand rules

Not legal advice; read from the sources the website already cites.

- Apple (Marketing Resources and Identity Guidelines, as recorded in `lumoxia-web/assets/badges/README.md`, read 2026-11-20): use the badge only to link to the app's App Store listing; do not redraw, recolour, crop or add effects; clear space a quarter of the badge height with nothing inside it; minimum height 40 px on screen. Our use: links to the listing, height 40 px, nothing placed beside it closer than 10 px.
- Google (Google Play badge guidelines, same README, read 2026-11-21): use the current artwork from the Partner Marketing Hub, unaltered; at least 28 px high; when shown next to another store badge it is the same size or larger; clear space a quarter of the badge height; use only to link to the listing. Our use: unaltered file, visible height about 40 px (Apple's size), linking to the listing.
- Neither store asks for a credit line next to the badge. The website carries a trademark line in its footer; the profile has no footer text of that kind, and this design adds none (requirements, Open question 4).
- Both files go in the repo root of `profile/` because `mark.png` already lives there and is referenced as `./mark.png`; no new directory.

## 3. README markup

Line numbers are those of current `main`. Match by text, not number, if other PRs have landed.

### Header block (replaces line 10)

Before (line 10):

```markdown
![The Royal Game of Ur](https://img.shields.io/badge/The%20Royal%20Game%20of%20Ur-coming%20soon-5a3b22?style=for-the-badge&logo=apple&logoColor=white)
```

After (line 10 becomes the blank line plus two lines below; line 9, the Website badge, stays as is):

```markdown

<a href="https://apps.apple.com/us/app/royal-game-of-ur-world-ed/id6829337933"><img src="./badge-app-store-v2.png" alt="Download The Royal Game of Ur on the App Store" height="40" /></a>
<a href="https://play.google.com/store/apps/details?id=art.lumoxia.royalgameofur"><img src="./badge-google-play-v2.png" alt="Get The Royal Game of Ur on Google Play" height="60" /></a>
```

Notes on the markup:

- The blank line starts a new paragraph, so the store badges sit on their own centred row under the Website badge instead of being baseline-aligned with a 28 px shields.io badge. Line 11 (blank) and line 12 (`</div>`) are untouched.
- `height` only, no `width`: GitHub keeps the aspect ratio. HTML `<img>` is used because Markdown cannot set an image height.
- Google height 60 and Apple height 40 follow the website: Google's English PNG carries 41 px of transparent margin on every side (opaque badge 564 x 168 in 646 x 250), so at 60 px high the visible badge is about 40 px, level with Apple's. The margin also supplies the clear space between the two badges; if the render shows them touching, add a trailing `&nbsp;` between the two `<a>` elements rather than changing the files.
- The two `<a>` elements are on separate lines with a newline between them; HTML collapses that to one space, giving a small gap.
- No `target` or `rel` attributes: GitHub strips them.

### Availability line (replaces line 26)

Before:

```markdown
> Coming soon to iPhone and iPad. It is not in the App Store yet.
```

After:

```markdown
> Available now on [iPhone and iPad](https://apps.apple.com/us/app/royal-game-of-ur-world-ed/id6829337933) and [Android](https://play.google.com/store/apps/details?id=art.lumoxia.royalgameofur).
```

Notes: names iPhone, iPad and Android (criterion 6); links sit on descriptive text, no bare URL (13); no "we", "our" or "team", and the brand is not named, so "Lumoxia.Art" spelling does not arise (12, D7); kept as a blockquote at the same place (D6) so the section keeps its shape. #5 deliberately keeps platform wording out of this line and out of its bullets' ownership of it, so no overlap.

## 4. Alt text and accessibility

- Alt text names the action and the store, and includes the game title so that a screen reader user hears what the link is for: "Download The Royal Game of Ur on the App Store", "Get The Royal Game of Ur on Google Play". These mirror the `aria-label` strings on lumoxia.art. Criterion 8 asks for the store name; the title is added deliberately.
- Each image is the only content of its link, so the alt text is the link name. No `title` attributes (GitHub shows them as tooltips only and screen readers read them twice).
- The text availability line repeats both links in words, so the information survives with images off, in Camo failure, or in a text-only reader.
- Touch target: both badges are at least 40 px high, above the 24 px minimum for pointer targets.
- Contrast: the badges are the stores' own artwork; their contrast is not ours to alter.

## 5. Light and dark rendering on GitHub

- Apple's black badge and Google's badge are both dark with a light grey outline on transparent surroundings. On the light theme they read as black buttons; on the dark theme (page background `#0d1117`) the outline keeps them visible. Neither needs a `<picture>` theme switch.
- Transparent PNG corners and margins mean no white box appears on dark backgrounds. The Apple raster must keep its alpha channel (checked in section 2).
- Verification includes one screenshot in each theme (section 7). If the dark theme loses the badge edge, the fallback is to leave the artwork unchanged and accept it, not to recolour (the guidelines forbid it).

## 6. Camo and path rules

- Camo proxies repo images referenced from the org profile; PNG by relative path was the fix already applied to `mark.png`. Both new files follow it: PNG, `./` relative, same directory.
- GitHub resolves `./file` against the profile README's own repo and branch, so the same markup works in the PR branch preview and on `main` after merge.
- File sizes are small (Google PNG about 5 KB class, Apple PNG expected under 15 KB); no size budget issue.

## 7. Verification

Before the PR, on the branch:

1. `file profile/badge-app-store-v2.png profile/badge-google-play-v2.png` shows PNG, 479 x 160 (alpha) and 646 x 250.
2. `shasum -a 256 profile/badge-google-play-v2.png` equals `f72611e2df8e88204009fd896d05d5e8e83c77009c63943bbffa169559934849`.
3. `grep -in "coming soon\|not in the app store" profile/README.md` prints nothing.
4. `grep -c "<img" profile/README.md` shows the logo plus the two store badges; every `<img>` has a non-empty `alt`.
5. Link check, final status after redirects: `curl -sL -o /dev/null -w "%{http_code}\n"` on the Apple URL and the Google URL, both 200 (200 on 2026-12-05).
6. Render check: open the README on the branch (`https://github.com/Lumoxia/.github/blob/<branch>/profile/README.md`) in a real browser; the two badges appear on one row under the Website badge, the same visible height, with a visible gap, and clicking each opens its listing. Capture the light and dark themes. If the browser is not signed in, this also covers the logged-out view.

After merge (the acceptance bar in the issue, "done when the live org page shows working store links and no coming-soon wording"):

7. Logged out: open `https://github.com/Lumoxia` and confirm the badges render and the page has no "coming soon" wording; or `curl -sL https://github.com/Lumoxia | grep -ci "coming soon"` is 0.
8. Raw files: `curl -sIL https://raw.githubusercontent.com/Lumoxia/.github/main/profile/badge-app-store-v2.png` and the Google one both answer 200 with `content-type: image/png`.
9. Click both badges once on the live page.

## 8. Alternatives considered

| Alternative | Why not |
|---|---|
| shields.io badges for both stores (`for-the-badge`, brown `5a3b22`, `logo=apple`, `logo=googleplay`) | Not the official artwork, so they do not meet the stores' badge rules, and they would not match the website. Zero files and reliable Camo, so kept as the documented **fallback** if the owner rejects the Apple rasterisation. Fallback markup: `[![App Store](https://img.shields.io/badge/App%20Store-5a3b22?style=for-the-badge&logo=apple&logoColor=white)](<apple url>)` and `[![Google Play](https://img.shields.io/badge/Google%20Play-5a3b22?style=for-the-badge&logo=googleplay&logoColor=white)](<play url>)`, placed on line 10 in the same row. |
| Apple SVG committed as is | The Camo rule in this repo says README images must be PNG; Camo is unreliable with SVG. |
| Mixed: Google PNG plus shields.io Apple | Two visual styles side by side; rejected in the requirements (D1-C). |
| Badges inline on the same row as the Website badge | Heights differ (28 px vs 40 and 60 px), so baselines misalign. A separate row is simpler. |
| Localised or per-theme badge files, `<picture>` | One English page, and both badges work on both themes. Extra files for no gain. |
| Apple link without `/us/` | Would open the visitor's own storefront, but the site uses the `/us/` form and Apple redirects anyway; keeping the two identical is easier to maintain (D3). |
| A new `profile/badges/` directory | One more path to mistype; `mark.png` already sets the precedent of files beside the README. |
| Badge row below the feature list instead of in the header | Pushes the main call to action off the first screen. |

## 9. Integration notes

This design touches exactly:

| README location (current lines) | Change |
|---|---|
| Line 10 only | Replaced by a blank line and two `<a><img></a>` lines. Lines 1-9, 11 and 12 are unchanged, and the header `<div align="center">` stays intact. |
| Line 26 only | Blockquote replaced by the availability line. |

Plus two new files: `profile/badge-app-store-v2.png` and `profile/badge-google-play-v2.png`. No other file is edited.

Overlap check against the other two specs under `.kiro/specs/`:

- `profile-game-facts-refresh` (#5) edits the three bullets on lines 22-24 and leaves line 26 and the header to this issue; it also stays away from platform wording in line 26. No shared lines. Its AC-7 depends on this design removing the "coming soon" text.
- `profile-links-section` (#6) edits only the Links section (lines 40-44), which grows and shifts everything below. No shared lines. It says it does not edit the badge row or line 26.
- This design adds 2 lines net above the bullets (line 10 becomes three lines) and leaves line 26 at one line, so the line numbers used by #5 shift by 2 after this lands first. Both other specs say to match by text; the integrator should do the same.
- If #5 or #6 ever add to the header, keep the order Website badge, then the store row.

Suggested merge order: #4 first (smallest, header only), then #5, then #6; any order works because the edited lines do not overlap, and the only conflicts expected are adjacent-line context.

## 10. Open questions (with recommended answers)

1. Does the owner accept a faithful PNG rasterisation of Apple's own SVG as "unmodified", given Apple publishes no PNG? Recommended: yes, since the artwork is unchanged and the PNG is only a container change for GitHub's image proxy; if not, use the shields.io fallback for both stores.
2. Should the PNG rasterisation tool or script be committed? Recommended: no; record the source URL, fetch date and the "rendered at 4x" note in the PR description, as the requirements say.
3. Do the badges and the Website badge need the same height? Recommended: no; different row, and the store badges are the call to action.
4. Should `&nbsp;` be added between the badges up front? Recommended: only if the render check shows no visible gap.

## Later change (badge files renamed)

After merge, the badge PNGs were cropped and padded for alignment (PR #8: 527 x 192 and 614 x 202, rendered at height 48) and then renamed to `profile/badge-app-store-v2.png` and `profile/badge-google-play-v2.png`, because GitHub's raw image cache kept serving the old bytes under the old names. The sizes and heights quoted above describe the first implementation.
