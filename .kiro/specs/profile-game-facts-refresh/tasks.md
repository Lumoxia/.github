# Tasks: Refresh the Royal Game of Ur section with launched-app facts

Spec phase 3 of 3 (tasks). Issue: Lumoxia/.github#5. Inputs: `requirements.md` (AC-1 to AC-11, claims C1 to C13) and `design.md` (bullets 1 to 4, checks V1 to V6), both approved. The owner's rulings: the British Museum clause is dropped; language wording is per platform.

## How these tasks are run

- **One integrator implements all three issues (#4, #5, #6) on a single branch and one PR, in the order #4, #5, #6**, unless told otherwise. This file covers #5 only. The #4 and #6 task files cover their own edits.
- Tasks anchor on **text, not line numbers**. Line numbers below are from `main` at d6bffdb and are only hints: after #4 lands the header block and the blockquote change, and after #5 the lines under it shift by one.
- Edit `profile/README.md` only, with the Edit tool and exact-match strings (macOS: no `sed -i` with newlines). Stage by explicit path (`git add profile/README.md`), never `-A`.
- Single plain git commands (`git -C <path> ...`), commit message via a file and `git commit -F`, push as a separate call with a literal branch name. Do not commit or push until the owner has said go-ahead.
- Every verification result is **pinned to the commit it was run on**: record `git -C <repo> rev-parse HEAD` (the branch tip when the check ran) plus the date and time in GMT, and repeat the check if the branch moves (rebase, new commit by #4 or #6) before the PR is opened.

## Task list

Mark each box when done. Notation: Req = requirement or acceptance criterion; Claim = requirements claim id; Check = design verification id.

### T1. Preflight: branch state and anchors

- [ ] Record the branch tip: `git -C /Users/giorsi/Development/kiro/lumoxia-dotgithub rev-parse HEAD` and `git -C ... status --short` (expect only `.kiro/` untracked, plus whatever #4 changed).
- [ ] Confirm each anchor string below is present exactly once in `profile/README.md` (grep, case-sensitive):
  - `- Eleven board designs, including one based on the original board in the British Museum`
  - `- Play a friend on one device, or play the computer`
  - `- Nine languages. Works offline, with no account, no ads and no tracking`
- [ ] If an anchor is missing or appears twice (another edit touched it), stop and report; do not edit by line number.
- Satisfies: AC-11. Verify: grep output pasted with the tip SHA and date.

### T2. Re-verify the facts (V1 to V6), immediately before editing

Run right before T3 to T5, not reuse the requirements run. Record, for each, the value read, the source (URL or repo path plus commit SHA of the app repo `main`), and the date and time in GMT. Save the results as a table for the PR description (T8).

- [ ] **V1 boards.** `curl -s 'https://itunes.apple.com/lookup?id=6829337933&country=us'`: description must say 15 standard and 24 holiday boards. Play listing text: 15 board designs and the festive count. Code: 15 `BoardDesign(` rows in iOS `BoardDesigns.swift` and in Android `BoardDesigns.kt`; 24 festive entries in iOS `FestiveBoards.swift`; count the entries in Android `FestiveBoards.kt` (not lines). Fetch files with `gh api repos/Lumoxia/<repo>/contents/<path> -H 'Accept: application/vnd.github.raw'`. Pin the app repo `main` SHAs (`gh api repos/Lumoxia/<repo>/commits/main -q .sha`).
- [ ] **V2 purchase and price.** Lookup `price` is `0.0`; description has the one-time purchase sentence; privacy page and terms page still say "optional, one-time purchase" and that boards and colours also unlock by playing. Record each page's "Last updated" date.
- [ ] **V3 languages (run again right before the commit in T9).** iOS lookup `version`, `currentVersionReleaseDate` and the "languages supported" text (expected: 13); Play listing "15 languages"; Android `locales_config.xml` entries (expected 15). If the iOS listing now says 15, use "Fifteen languages" in T4 instead of the per-platform sentence, and note it in the PR. Also record the 14-codes versus 13-text discrepancy on the App Store, as the design says.
- [ ] **V4 privacy phrases.** Privacy and age-suitability pages still contain "no accounts", "no ads", "no analytics", "no tracking", "works offline". If a phrase is gone, remove that phrase from the bullet in T4 and report.
- [ ] **V5 Welsh excluded.** `gh pr view 102 -R Lumoxia/Royal-Game-of-Ur-iOS --json state` and `gh pr view 28 -R Lumoxia/lumoxia-web --json state`. Report the states. Even if merged, Welsh is not added by this change unless the store listings now count it.
- [ ] **V6 voice and brand.** Run later in T7 against the final text.
- Satisfies: AC-1, AC-2, AC-3, AC-4, AC-5, AC-10; Claims C2, C5 to C10, C13. Verify: a results table with value, source, GMT time, and the SHAs of this repo's branch tip and of each app repo `main`. A result with no SHA or time is not accepted.

### T3. Boards bullet (claims C2, C3)

- [ ] Replace this exact line:
  `- Eleven board designs, including one based on the original board in the British Museum`
  with:
  `- Fifteen board designs, plus twenty-four festive boards that appear on their festival and stay`
- Satisfies: AC-1, AC-9 (no new personal name), design bullet 1. The British Museum clause is deliberately dropped (owner ruling). If the owner later confirms it, the PR note says so and the clause is restored as in design section 5 item 2; this task does not do that on its own.
- Verify: grep that `Eleven` and `British Museum` are absent from the section; the new line is present once. Cite V1 results (T2).

### T4. Languages, platforms, offline, privacy bullet (claims C5 to C9, C11)

- [ ] Replace this exact line:
  `- Nine languages. Works offline, with no account, no ads and no tracking`
  with:
  `- Sixteen languages on iPhone and iPad, with Welsh arriving in the next update, and fifteen on Android, with Welsh coming soon. Works offline, with no account, no ads and no tracking`
  (Revised by the owner ruling of 2026-12-05; the first wording was `Thirteen languages on iPhone and iPad, fifteen on Android`. Source of truth for iOS: the app's `CFBundleLocalizations` and language picker, not the App Store listing.)
- Satisfies: AC-2, AC-3, AC-5, AC-6, design bullet 3. Welsh is counted for iOS and marked as not yet released.
- Verify: grep that `Nine languages` and `Thirteen` are absent; the new line names iPhone, iPad and Android and says Welsh is coming. Cite V3, V4, V5 results.

### T5. Purchase bullet (claim C10)

- [ ] Insert a new line directly after the bullet from T4 (anchor on that text), before the blank line that precedes the blockquote or availability line:
  `- Free to play. One optional, one-time purchase opens every board and stone colour, and everything also unlocks by playing`
- Satisfies: AC-4, design bullet 4. The "Play a friend on one device, or play the computer" bullet stays untouched between the boards bullet and the languages bullet.
- Verify: the section shows four bullets in this order: boards, play a friend, languages, purchase. The new line appears once. Cite V2.

### T6. Leave other lines alone

- [ ] Do not edit the intro sentence (`One of the oldest known board games, played in Mesopotamia about 4,500 years ago...`), the header block, the blockquote or availability line, the Approach, About or Links sections. The #4 and #6 tasks own the first, second and last.
- Satisfies: AC-11, AC-7 (the "coming soon" removal is #4's).
- Verify: `git -C <repo> diff -- profile/README.md` shows #5's hunk only in the game bullet list: two lines replaced and one added, in this task's scope. With #4 and #6 on the same branch, their hunks are in the header, the line after the bullets and the Links section, and none overlap with this hunk's lines.

### T7. Voice, brand and wording checks (V6)

- [ ] Run `grep -inE "\b(we|our|us|team)\b" profile/README.md`: no match in the section or anywhere on the page (check it is empty or a match not from #5's lines).
- [ ] Confirm no employer or job title and no personal name was added by #5 (only the existing About line names a person).
- [ ] Confirm the four bullets use "colour" (British spelling) and word numbers.
- [ ] Run `grep -in "coming soon" profile/README.md`: report the result. It is expected to be empty only after #4's tasks have run; before that it is #4's.
- Satisfies: AC-7, AC-8, AC-9. Verify: command output pasted with the branch tip SHA and GMT time.

### T8. PR description material

- [ ] Write the PR description (to a file for `gh pr create --body-file`, written with the Write tool) with: the changed claims table (current text, new text, value, source, GMT time) from T2; the pinned SHAs (this repo's branch tip when checks ran, and each app repo `main` SHA); the V3 note (expiry: iOS ship of Japanese and Korean, or Welsh merge, changes the line); the note on the App Store 13-versus-14 discrepancy; the owner's ruling on the British Museum clause and how to restore it; the not-checked list (installed binaries, other storefronts, native-speaker review, Android festive count taken from store text if the entry count was not possible).
- [ ] State that the website still says eleven boards and nine languages (out of scope; follow-up issue on lumoxia-web recommended).
- [ ] The PR is one PR for #4, #5 and #6; the description carries a section per issue and `Closes #4`, `Closes #5`, `Closes #6` lines, with this task file's table as the #5 section.
- Satisfies: AC-10. Verify: each row has a source and a pinned time; the file contains all three issue sections.

### T9. Final re-check, then hand over for approval

- [ ] Re-run V3 (languages) and V5 (Welsh states) one more time right before the commit, since they are the facts most likely to move. If the result changed, update T4 and the PR table and note the old and new values.
- [ ] If the branch tip changed after T2 (rebase, #4 or #6 commits), re-run T1 anchors and T7 on the new tip and record the new SHA.
- [ ] Show the owner the full `git diff -- profile/README.md` and the PR description. Commit, push and open the PR only after the owner says go-ahead (single plain commands, message via `git commit -F`, push as a separate call).
- Satisfies: AC-2, AC-3, AC-10, AC-11. Verify: re-run results pinned with SHA and GMT time; owner go-ahead recorded before any commit.

### T10. Post-merge check (after the owner merges)

- [ ] Open `https://github.com/Lumoxia` logged out and confirm the four bullets render as written and the page has no "coming soon" wording (shared with #4).
- [ ] Re-read V1 to V3 sources once and record whether anything moved since the PR was opened; if so, open a follow-up issue rather than editing silently.
- Satisfies: AC-1 to AC-8 on the live page. Verify: screenshot or text read of the live page, with the date and the commit SHA of `main` that was deployed.

## Traceability

| Requirement | Tasks |
|-------------|-------|
| AC-1 (board count) | T2 (V1), T3 |
| AC-2 (language count) | T2 (V3), T4, T9 |
| AC-3 (Welsh excluded) | T2 (V5), T4, T9 |
| AC-4 (purchase) | T2 (V2), T5 |
| AC-5 (privacy claim) | T2 (V4), T4 |
| AC-6 (Android named) | T4 |
| AC-7 (no coming soon) | T6, T7 (owned by #4) |
| AC-8 (voice, brand) | T7 |
| AC-9 (no new personal name) | T3, T7 |
| AC-10 (PR sources, pinned) | T2, T8, T9 |
| AC-11 (only named lines edited) | T1, T6, T9 |

## Not done by these tasks

Website fixes, Welsh, store badges and availability line (#4), Links section (#6), the British Museum clause (restored only on the owner's confirmation), and installed-binary checks.
