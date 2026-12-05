# Tasks: music, policy and community links in the profile

Spec phase 3 for [Lumoxia/.github#6](https://github.com/Lumoxia/.github/issues/6). Requirement IDs (AC n, D n, Q n) refer to `requirements.md`; the markup comes from `design.md`. The owner approved both, with the album title **Gold Ribbons on Fir** (published plural spelling).

## Integration rule (read first)

`profile/README.md` is edited by three issues. ONE integrator implements the tasks of #4 (`profile-live-store-badges`), #5 (`profile-game-facts-refresh`) and #6 (this spec) on a single branch and a single pull request, in the order #4, #5, #6 unless told otherwise. Therefore:

- Anchor every edit on text, never on line numbers. This spec's anchor is the `## Links` heading and the three bullets under it (the lines starting `- Website:`, `- Patreon:`, `- GitHub:`), ending at the blank line before `<div align="center">` of the footer.
- Touch nothing outside that block. Do not edit the header badges, the "Coming soon" line, the game section, "Approach" or "About" (owned by #4 and #5).
- Tasks 1-3 are preparation and may run before the other issues; tasks 4-8 run after #4 and #5 are applied on the branch.
- Pin every verification result to the commit it was run on: record `git rev-parse HEAD` of the branch next to each result. If the branch moves (new commit, rebase, merge from `main`), repeat the checks marked "repeat" and say so; results from an older commit are not valid for the final commit.
- Use single plain git commands (`git -C <path> ...`), stage only the files named, and never `git add -A` or `git commit -a`. One commit for this issue's edit, message from a file via `git commit -F`. Push and PR are the integrator's, not this task list's.

## Tasks

- [ ] **1. Branch and baseline** (supports AC 10)
  - Confirm the integrator's single branch exists and note `git rev-parse HEAD` as `BASE`. If the branch does not exist yet, stop and ask the integrator; do not create a second branch for #6.
  - Change: none.
  - Verify: `git -C <repo> status --short` shows no unrelated staged files; record `BASE`.

- [ ] **2. Re-curl every link and record the status table** (AC 5, 6, 7; design "Link checking")
  - Run, for each URL below (the final markup in task 5 uses exactly these):
    `curl -sL -A "Mozilla/5.0" -o /dev/null -w '%{http_code} %{url_effective}\n' "<url>"`
  - URLs (21): Website `https://lumoxia.art`; GitHub `https://github.com/Lumoxia`; Bronze and Hide on Apple Music `https://music.apple.com/us/album/bronze-and-hide-from-the-royal-game-of-ur-world-edition/6827675162`, Spotify `https://open.spotify.com/album/3591BC0EX4SsGEkS4cTac6`, Amazon Music `https://music.amazon.co.uk/albums/B0HPHDCLP1`, Deezer `https://www.deezer.com/en/album/1132172601`, YouTube `https://www.youtube.com/watch?v=C2Y9CObyl18&list=OLAK5uy_kZqkdtaxOQ-6__bOQfdZhl1vRiU-P_OhA`, Tidal `https://tidal.com/album/573680338`; Gold Ribbons on Fir on Apple Music `https://music.apple.com/us/album/gold-ribbons-on-fir-from-the-royal-game-of-ur/6827674541`, Spotify `https://open.spotify.com/album/4wx38uN5KqVOQ8VumAmhCd`, Amazon Music `https://music.amazon.co.uk/albums/B0HPH1BXRP`, Deezer `https://www.deezer.com/en/album/1132172641`, YouTube `https://www.youtube.com/watch?v=t9_UGeoSsRg&list=OLAK5uy_lf7ggvxhI3i-ebv8onflwY9Ks-ANgxiC4`, Tidal `https://tidal.com/album/573680370`; Instagram `https://www.instagram.com/lumoxia.art/`; X `https://x.com/lumoxia_art`; Patreon `https://www.patreon.com/lumoxia_art`; Support `https://lumoxia.art/royal-game-of-ur/support/`; Privacy `https://lumoxia.art/royal-game-of-ur/privacy/`; Terms of Service `https://lumoxia.art/royal-game-of-ur/terms/`; Age Suitability `https://lumoxia.art/royal-game-of-ur/age-suitability/`.
  - Change: none; write the table (label, URL, status, date, `HEAD` sha at the time) into the PR description draft or a scratch note outside the repo.
  - Verify: every status is 200. Any other status stops the work for that URL: do not remove or replace it silently; report to the integrator and the owner (AC 1b, 7).
  - Repeat: right before the edit (task 5) and again before merge (task 8).

- [ ] **3. Re-check the weaker Tidal festive match, and Instagram and X, in a browser** (AC 1b, 7; design "Re-verification flag")
  - Open `https://tidal.com/album/573680370` in a real browser (nothing logged in, nothing saved). Confirm: title "Gold Ribbons on Fir (From "The Royal Game of Ur World Edition") [Festive Tracks]", artist Giorgio Orsi, 25 tracks, first track "Gold Ribbons on Fir", last "A Feast for the Crown", release 26 October 2026.
  - Open the Instagram and X URLs once and confirm each shows the Lumoxia.Art page, not a login wall or error page.
  - Change: none.
  - Verify: write one line per page (what was seen, date). If the Tidal check fails, drop only the Tidal entry from the festive bullet in task 5 and tell the owner; never guess a replacement URL. If Instagram or X fails, hold the change and ask the owner (AC 7).

- [ ] **4. Wait for #4 and #5 on the branch, then re-locate the anchor** (AC 10)
  - Confirm #4 and #5 are applied (or the integrator says to run #6 first). Find the block by text: `grep -n '^## Links' profile/README.md` and read the three bullets after it.
  - Change: none.
  - Verify: the block is still exactly the three bullets `- Website: **[lumoxia.art](https://lumoxia.art)**`, `- Patreon: **[patreon.com/lumoxia_art](https://www.patreon.com/lumoxia_art)**`, `- GitHub: **[github.com/Lumoxia](https://github.com/Lumoxia)**`. If another issue changed it, stop and ask the integrator.

- [ ] **5. Replace the Links block** (AC 1, 1a, 1c, 2, 3, 4, 6, 8, 9; D1-D6)
  - Re-run task 2 immediately before this edit.
  - Change: in `profile/README.md`, replace the three bullets under `## Links` (keep the heading, the blank line after it, and the blank line before the footer `<div align="center">`) with exactly:

```markdown
- **Studio:** [Website](https://lumoxia.art) · [GitHub](https://github.com/Lumoxia)
- **Music, Bronze and Hide:** [Apple Music](https://music.apple.com/us/album/bronze-and-hide-from-the-royal-game-of-ur-world-edition/6827675162) · [Spotify](https://open.spotify.com/album/3591BC0EX4SsGEkS4cTac6) · [Amazon Music](https://music.amazon.co.uk/albums/B0HPHDCLP1) · [Deezer](https://www.deezer.com/en/album/1132172601) · [YouTube](https://www.youtube.com/watch?v=C2Y9CObyl18&list=OLAK5uy_kZqkdtaxOQ-6__bOQfdZhl1vRiU-P_OhA) · [Tidal](https://tidal.com/album/573680338)
- **Music, Gold Ribbons on Fir (festive):** [Apple Music](https://music.apple.com/us/album/gold-ribbons-on-fir-from-the-royal-game-of-ur/6827674541) · [Spotify](https://open.spotify.com/album/4wx38uN5KqVOQ8VumAmhCd) · [Amazon Music](https://music.amazon.co.uk/albums/B0HPH1BXRP) · [Deezer](https://www.deezer.com/en/album/1132172641) · [YouTube](https://www.youtube.com/watch?v=t9_UGeoSsRg&list=OLAK5uy_lf7ggvxhI3i-ebv8onflwY9Ks-ANgxiC4) · [Tidal](https://tidal.com/album/573680370)
- **Follow Lumoxia.Art:** [Instagram](https://www.instagram.com/lumoxia.art/) · [X](https://x.com/lumoxia_art) · [Patreon](https://www.patreon.com/lumoxia_art)
- **The Royal Game of Ur:** [Support](https://lumoxia.art/royal-game-of-ur/support/) · [Privacy](https://lumoxia.art/royal-game-of-ur/privacy/) · [Terms of Service](https://lumoxia.art/royal-game-of-ur/terms/) · [Age Suitability](https://lumoxia.art/royal-game-of-ur/age-suitability/)
```

  - Use the Edit tool (or a text replace), not line numbers. If task 3 dropped Tidal for the festive album, remove only ` · [Tidal](https://tidal.com/album/573680370)` and note it in the PR.
  - Verify: `git -C <repo> diff -- profile/README.md` for this change shows only the `## Links` block (three bullets removed, six added); no other hunk. Compare against the markup above character for character (no `&amp;`, middle dots U+00B7).

- [ ] **6. Check the added text against the voice and brand rules** (AC 4, 9, 10)
  - Change: none.
  - Verify: in the six new bullets, `grep -n -iE '\b(we|our|us|team)\b'` finds nothing; no employer or job-title text; "Lumoxia.Art" is the spelling in "Follow Lumoxia.Art"; every link has descriptive text and no raw URL is visible as text (the URLs appear only inside parentheses).

- [ ] **7. Cross-check links against the requirements tables and the live site** (AC 1, 2, 5)
  - Change: none.
  - Verify: extract all URLs from the six new bullets and compare with the list in task 2 (the set must be identical: 2 + 6 + 6 + 3 + 4 = 21 links; count them and record the number). Confirm the Bronze and Hide store URLs and the four policy URLs still equal the `href`s on the live lumoxia.art (`curl -sL https://lumoxia.art | grep -oE 'href="[^"]+"'`, and the policy pages' navigation for Privacy and Support). Any mismatch: report, do not edit silently.

- [ ] **8. Final link check and render check, pinned to the commit** (AC 1-10)
  - Rebase or merge `main` first if the integrator's branch is behind; then record `FINAL=$(git rev-parse HEAD)` after committing this issue's change (commit staged `profile/README.md` only, message via `git commit -F <file>`).
  - Repeat task 2 on the final README (extract the URLs from the file, not from this list) and the task 7 comparison.
  - Render check: view the branch's `profile/README.md` on GitHub (or a local Markdown preview) and confirm six bullets display as wrapped lines, all links clickable, the footer block below is intact.
  - Verify and record: the status table with the line "run on commit `<FINAL>`; repeat if the branch has moved". If the branch moves afterwards, rerun task 2 and this render check and update the pinned commit.

- [ ] **9. Hand over** (AC 10)
  - Change: none to files. Give the integrator: the pinned status table, the Tidal/Instagram/X browser notes, the list of owner overrule items from `design.md` (title spelling now settled as "Gold Ribbons on Fir"; suffix omitted; descriptive text for the three existing links; Patreon under "Follow Lumoxia.Art"), and the open points that are not part of this change (lumoxia.art does not list the festive album or Instagram and X; both are separate website changes).
  - Verify: the PR description for #6 contains `Closes #6` only if the integrator's single PR is meant to close it (the integrator decides); no GitHub comment is posted by this task list.

## Out of scope

Everything listed under "Out of scope" in `requirements.md`, plus: editing any file other than `profile/README.md`, changing lumoxia.art, creating a second branch or PR for #6, and any automated link-check job.
