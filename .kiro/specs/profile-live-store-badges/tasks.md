# Tasks: live App Store and Google Play badges on the org profile

Phase 3 for [Lumoxia/.github#4](https://github.com/Lumoxia/.github/issues/4). Implements the approved `requirements.md` (criteria numbered 1 to 14, decisions D1 to D7) and `design.md` (sections 1 to 10). Nothing here is implemented yet.

## Execution rules

- **One integrator, one branch, one PR.** A single integrator implements the tasks of all three issues (#4, #5, #6) on one branch and opens one PR, in the order #4, #5, #6 unless told otherwise. This file covers #4 only.
- **Anchor on text, not line numbers.** #4 runs first, but later edits shift lines (this one adds 2 lines above the bullets). Each README task names the exact text to find. If the text is not found exactly once, stop and report rather than guessing.
- Stage only the named paths (`git add <path>...`); never `git add -A`. Write commit messages with a file and `git commit -F`.
- Do not push to `main`; no merge by the integrator.
- **Pin every verification result to the commit it ran on.** Record `git rev-parse HEAD` next to each result. If the branch moves afterwards (another issue's tasks, a rebase), repeat the checks on the new HEAD and say which commit each result belongs to.
- Keep any scratch files (downloads, the rasteriser script) outside the repo, in a new empty directory.

Legend: **[README]** = touches `profile/README.md`. Criteria IDs refer to the numbered list in `requirements.md`.

## Tasks

- [ ] **T1. Fetch the Google Play badge.** Criteria 1-3, 7, 10; design section 2.
  - Download `https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png` to `profile/badge-google-play-v2.png`, unchanged.
  - Files: `profile/badge-google-play-v2.png` (new).
  - Verify: `file` reports `PNG image data, 646 x 250`; `shasum -a 256` is `f72611e2df8e88204009fd896d05d5e8e83c77009c63943bbffa169559934849` (the file the live site uses). If Google's file has changed, compare with `lumoxia-web/assets/badges/google-play/en.png`, report the difference, and ask before committing a different artwork.

- [ ] **T2. Fetch Apple's badge source and confirm it is the unmodified original.** Criteria 7, 10; design section 2.
  - Download the zip from `https://toolbox.marketingtools.apple.com/api/v2/badges/download-on-the-app-store/black/en-us/download` into a scratch directory, unzip, take `black.svg`.
  - Files: none in the repo.
  - Verify: `cmp black.svg <lumoxia-web>/assets/badges/app-store/en.svg` reports identical (it was on 2026-12-05); header shows `width="119.66407" height="40"`. If it differs, report it before rasterising.

- [ ] **T3. Rasterise Apple's badge to PNG.** Criteria 7, 10, 11; design section 2 ("Rasterising the Apple badge").
  - Render `black.svg` at 4x to 479 x 160 px, RGBA, transparent background, no crop, recolour or effects. Use a throwaway Swift script (NSImage plus ImageIO) kept outside the repo, because `rsvg-convert`, ImageMagick and Inkscape are not installed. Do not commit the script.
  - Files: `profile/badge-app-store-v2.png` (new).
  - Verify: `file` reports `PNG image data, 479 x 160` with an alpha channel; open the image and confirm it is the unmodified black badge with its grey outline and no white box on the transparent area.
  - Gate: design Open question 1 (owner accepts the rasterisation as "unmodified") was approved with the design. If the owner later rejects it, skip T3 and use the shields.io fallback in T5 (see "Fallback").

- [ ] **T4. Commit the two assets.** Criteria 7, 14.
  - `git add profile/badge-google-play-v2.png profile/badge-app-store-v2.png`, commit with `-F`.
  - Files: the two PNGs only.
  - Verify: `git show --stat HEAD` lists exactly those two files. Record the commit id.

- [ ] **T5. [README] Replace the "coming soon" badge with the store badge row.** Criteria 1, 2, 5, 7-10, 14; design section 3.
  - Anchor: the single line beginning `![The Royal Game of Ur](https://img.shields.io/badge/The%20Royal%20Game%20of%20Ur-coming%20soon`. Replace that one line, and nothing else, with a blank line followed by:

    ```markdown
    <a href="https://apps.apple.com/us/app/royal-game-of-ur-world-ed/id6829337933"><img src="./badge-app-store-v2.png" alt="Download The Royal Game of Ur on the App Store" height="40" /></a>
    <a href="https://play.google.com/store/apps/details?id=art.lumoxia.royalgameofur"><img src="./badge-google-play-v2.png" alt="Get The Royal Game of Ur on Google Play" height="60" /></a>
    ```

  - Leave the Website badge line (`[![Website](https://img.shields.io/badge/lumoxia.art-...`) directly above, the blank line and the closing `</div>` below it, unchanged.
  - Files: `profile/README.md`.
  - Verify: the diff of this task shows one line removed and three lines added (blank plus two); `grep -c "coming%20soon" profile/README.md` is 0; both `<img>` have a non-empty `alt`; the `<div align="center">` block is still closed.
  - Fallback (only if T3 is skipped): use the shields.io badges in design section 8 on the same line instead of the two `<a><img>` lines.

- [ ] **T6. [README] Replace the "Coming soon" blockquote with the availability line.** Criteria 4, 6, 12, 13, 14; design section 3.
  - Anchor: the single line beginning `> Coming soon to iPhone and iPad.` Replace that one line with:

    ```markdown
    > Available now on [iPhone and iPad](https://apps.apple.com/us/app/royal-game-of-ur-world-ed/id6829337933) and [Android](https://play.google.com/store/apps/details?id=art.lumoxia.royalgameofur).
    ```

  - Do not edit the feature bullets above it (issue #5) or any other line.
  - Files: `profile/README.md`.
  - Verify: the diff shows one line removed and one added; `grep -in "coming soon\|not in the app store" profile/README.md` prints nothing; the new line contains no "we", "our" or "team" and no bare URL as visible text.

- [ ] **T7. Commit the README edits.** Criteria 14.
  - `git add profile/README.md`, commit with `-F`. If the integrator is combining issues, this can be one commit per issue (#4's commit ends here) so the history shows what belongs to which issue.
  - Files: `profile/README.md`.
  - Verify: `git show --stat HEAD` lists only `profile/README.md`; record the commit id.

- [ ] **T8. Static checks on the branch.** Criteria 1-5, 7, 8, 12-14.
  - Run on the branch HEAD after T7 (and again at the final HEAD if #5 or #6 land on top):
    1. `file profile/badge-app-store-v2.png profile/badge-google-play-v2.png` (PNG, 479 x 160 alpha and 646 x 250).
    2. `shasum -a 256 profile/badge-google-play-v2.png` matches T1.
    3. `grep -in "coming soon\|not in the app store" profile/README.md` is empty.
    4. Every `<img` in the README has `alt=""` with text, and every store `src` starts with `./`.
    5. `curl -sL -o /dev/null -w "%{http_code}\n"` on the Apple URL and on the Google URL; both 200 after redirects (both were 200 on 2026-12-05).
    6. `git diff --stat <base>..HEAD` for #4's commits shows only the two PNGs and `profile/README.md`.
  - Verify: record each output with the commit id it ran on (`git rev-parse HEAD`), in the PR description.

- [ ] **T9. Render check on the branch (light and dark).** Criteria 3, 9, 10; design sections 5 and 7.
  - Open `https://github.com/Lumoxia/.github/blob/<branch>/profile/README.md` in a real browser, after the branch is pushed by the integrator. Confirm: the two badges are on one row under the Website badge, with the same visible height and a visible gap; both images load; each click opens its listing. Capture the light and dark themes.
  - If the badges touch, add `&nbsp;` between the two `<a>` elements (design Open question 4), then repeat T8 and T9 on the new commit. If the dark theme hides the badge edge, accept it; do not recolour.
  - Verify: screenshots saved with the commit id they were taken on. State if the browser was signed in.

- [ ] **T10. After merge: logged-out check.** Criteria 3, 4; the issue's "done when".
  - After the PR is merged by the owner (not by the integrator): open `https://github.com/Lumoxia` logged out; the badges render and no "coming soon" wording appears (`curl -sL https://github.com/Lumoxia | grep -ci "coming soon"` is 0); `curl -sIL https://raw.githubusercontent.com/Lumoxia/.github/main/profile/badge-app-store-v2.png` and the Google file answer 200 with `content-type: image/png`; click both badges once.
  - Verify: record results with the merge commit id on `main`. If the page is cached, wait and repeat before reporting a failure.

## Requirements coverage

| Criterion | Tasks |
|---|---|
| 1, 2 (links) | T5, T6, T8.5 |
| 3 (renders, opens listing) | T9, T10 |
| 4 (no "coming soon") | T6, T8.3, T10 |
| 5 (remove shields.io badge) | T5 |
| 6 (availability line) | T6 |
| 7 (PNG, relative) | T1, T3, T5, T8.4 |
| 8 (alt text) | T5, T8.4 |
| 9 (header valid, Website badge kept) | T5, T9 |
| 10 (unmodified, size, clear space) | T1-T3, T5, T9 |
| 11 (fallback if no unmodified PNG) | T3 gate, T5 fallback |
| 12, 13 (voice, links on text) | T6 |
| 14 (touch only listed lines) | T4, T7, T8.6 |

## README touch map (for the integrator)

| Task | Anchor text in `profile/README.md` | Effect |
|---|---|---|
| T5 | the line starting `![The Royal Game of Ur](https://img.shields.io/badge/...coming%20soon...` | 1 line becomes 3 (blank plus two `<a><img>`) |
| T6 | the line starting `> Coming soon to iPhone and iPad.` | 1 line becomes 1 |

Tasks T1-T4 and T8-T10 touch no README line. #5 (bullets under "The Royal Game of Ur") and #6 (the Links section) use different anchors and do not overlap with these two, so they apply cleanly after this one in either order.

## Out of scope

Everything listed as out of scope in `requirements.md`: the "Nine languages" claim, other sections' copy, "Lumoxia.Art" renaming outside the availability line, org avatar and logo, localised badges, and website changes.

Not checked while writing this file: any of the commands above (nothing was run for this phase); GitHub's rendering of the two-badge row.

## Later change (badge files renamed)

After merge, the badge PNGs were cropped and padded for alignment (PR #8: 527 x 192 and 614 x 202, rendered at height 48) and then renamed to `profile/badge-app-store-v2.png` and `profile/badge-google-play-v2.png`, because GitHub's raw image cache kept serving the old bytes under the old names. The sizes and heights quoted above describe the first implementation.
