# Design: Refresh the Royal Game of Ur section with launched-app facts

Spec phase 2 of 3 (design). Issue: Lumoxia/.github#5. Requirements: `requirements.md` in this folder (approved by the owner). Related specs read for overlap: `../profile-live-store-badges/requirements.md` (#4) and `../profile-links-section/requirements.md` (#6).

The change is a text edit to three bullets in `profile/README.md`, plus one new bullet. No code, no new files in the repo.

## 1. Approach

Replace the three feature bullets under "## The Royal Game of Ur" with four bullets whose every claim is in the requirements claim table (section 5 there) and passes the re-verification steps in section 4 below. Leave the intro sentence (line 20) and the blockquote (line 26) alone: the blockquote belongs to #4.

Principles:

- Store listings and app code are authoritative; the website is a lagging copy (requirements D6).
- A number appears only where it is true on every platform named next to it.
- Anything not verified from a source is left out, not hedged.
- Wording stays in the existing style: plain sentences, number words ("Eleven", "Nine"), no emoji, no marketing adjectives, no "we".

## 2. Before and after, claim by claim

Claim ids (C1 to C13) are those of the requirements table.

### Bullet 1: boards (README line 22; claims C2, C3)

Before:

```
- Eleven board designs, including one based on the original board in the British Museum
```

After (default; see section 3 for the British Museum clause):

```
- Fifteen board designs, plus twenty-four festive boards that appear on their festival and stay
```

Why: C2 is 15 standard designs plus 24 festive (S6, S7, S8, S9). The festive boards are kept as a separate clause because they are not part of the unlock ladder, so "thirty-nine boards" would blur two different things (requirements D1). The clause "appear on their festival and stay" is the stores' own meaning ("remain permanently accessible afterward").

### Bullet 2: modes (README line 23; claim C4)

Before and after, unchanged:

```
- Play a friend on one device, or play the computer
```

Why: C4 is true (S3, S4, S6). Not touching it keeps the diff to what the issue asks.

### Bullet 3: languages, platforms, offline, privacy (README line 24; claims C5 to C9, C11)

Before:

```
- Nine languages. Works offline, with no account, no ads and no tracking
```

After:

```
- Sixteen languages on iPhone and iPad, with Welsh arriving in the next update, and fifteen on Android, with Welsh coming soon. Works offline, with no account, no ads and no tracking
```

(Revised after the owner ruling of 2026-12-05; the first design wording was "Thirteen languages on iPhone and iPad, fifteen on Android".)

Why:

- C5: "Nine" is false everywhere. The two shipped apps differ: the App Store listing says 13 (S6), Google Play says 15 (S7, S9). The sentence is true for each platform it names (requirements D2, recommended option).
- C11: this wording names iPhone, iPad and Android, which meets AC-6 without touching line 26.
- C6 to C9: "Works offline", "no account", "no ads", "no tracking" are supported by the privacy policy and the stores (S2, S4, S6) and stay word for word (requirements D3).

### Bullet 4: purchase (new, inserted after bullet 3; claim C10)

Before: no such bullet.

After:

```
- Free to play. One optional, one-time purchase opens every board and stone colour, and everything also unlocks by playing
```

Why: C10 is supported by S2, S5, S6, S7 ("one optional, one-time purchase that opens every board and stone colour", "boards and colours also unlock for free by playing"). "Free to play" is supported by price 0.0 on the App Store (S6) and by the store metadata (S8); this answers requirements Q5 with yes. British spelling "colour" matches the site and the policy text.

### Unchanged lines (claims C1, C12, C13)

- C1: the "Coming soon" blockquote (line 26) and the header badge (line 10) are #4's. This design does not touch them and does not depend on their final wording (section 6).
- C12: line 20 "about 4,500 years ago" is compatible with "more than 4,500 years ago" in both listings; no change.
- C13: Welsh is counted for iOS (16) and marked as arriving in the next update, and named as coming soon for Android (owner ruling 2026-12-05, AC-3).

### Resulting section (when #4 has not landed; line 26 shown as it is today)

```
## The Royal Game of Ur

One of the oldest known board games, played in Mesopotamia about 4,500 years ago. This version has new art and simple rules.

- Fifteen board designs, plus twenty-four festive boards that appear on their festival and stay
- Play a friend on one device, or play the computer
- Sixteen languages on iPhone and iPad, with Welsh arriving in the next update, and fifteen on Android, with Welsh coming soon. Works offline, with no account, no ads and no tracking
- Free to play. One optional, one-time purchase opens every board and stone colour, and everything also unlocks by playing

> Coming soon to iPhone and iPad. It is not in the App Store yet.
```

The last line is replaced by #4's availability line; it is shown only so the result is readable.

## 3. The language decision and its consequence

Decision (revised by the owner ruling of 2026-12-05, which supersedes the first D2 wording below): the app's supported languages are the source of truth, so the line reads "Sixteen languages on iPhone and iPad, with Welsh arriving in the next update, and fifteen on Android, with Welsh coming soon". The App Store listing (13 in the text, 14 codes, version 1.0.0) lags the app. Alternative: "Fifteen languages on iPhone and iPad and on Android, with Welsh coming soon to both" (states only what is shipped). The consequences below describe the earlier 13/15 wording and are kept as history.

Earlier decision (requirements D2 first wording): name each platform, "Thirteen languages on iPhone and iPad, fifteen on Android".

Consequences (earlier wording):

- True today on each platform and matches each store listing.
- The line carries a built-in expiry: it becomes wrong the day an iOS update ships Japanese and Korean (iOS `main` already has them, S8). The re-verification step (section 4, V3) therefore runs again immediately before merge. If iOS has shipped 15 by then, the line collapses to "Fifteen languages."
- Welsh (iOS #102, web #28) will change the numbers again. That is a later edit and is deliberately not anticipated (requirements Q4). The line should not be written as "up to" or "sixteen soon".
- A visitor sees a difference between platforms, which is accurate but slightly awkward. The owner accepted this by approving the requirements.
- Neither store text says "13 on iOS" in those words: the App Store says "13 languages supported", the storefront metadata lists 14 ISO codes (no Tagalog, because the listing language list maps `fil` away, S6), and the iOS metadata names thirteen locales (S8). The design uses the listing's own text, 13, and the PR records the 14 versus 13 discrepancy as a note rather than guessing which is right. If the owner prefers the 14, that is a one-word change.

## 4. Re-verification and pinning

Every fact is re-read at implementation time, not reused from the requirements run. The PR description carries a table of the changed claims with: claim, new value, source URL or repo path, exact quote or count, and the date and time (GMT) read. It also names the app version or commit read.

| Id | Fact | How to re-verify | Pin in PR |
|----|------|------------------|-----------|
| V1 | Board count 15 plus 24 festive | App Store: `curl -s 'https://itunes.apple.com/lookup?id=6829337933&country=us'`, read `description` ("15 standard boards and 24 holiday boards"). Play: fetch the listing page and read "15 board designs" and the festive count. Code: count `BoardDesign(` rows in `BoardDesigns.swift` (15) and `FestiveBoards.swift` (24) on iOS `main`; in `BoardDesigns.kt` (15) on Android `main` (festive: read the `FestiveBoards.kt` list and count entries, because a plain grep counts the line, not the entries) | store version, repo commit SHA, counts |
| V2 | Free to play and optional purchase | Same lookup: `price` is `0.0`; description contains the one-time purchase sentence; privacy page (S2) and terms (S5) contain "optional, one-time purchase" and "unlock ... by playing" | version, page "Last updated" dates |
| V3 | Languages: 13 iOS, 15 Android | iOS: lookup `description` ("13 languages supported") and `languageCodesISO2A`; Play: "15 languages" text; Android `locales_config.xml` entries (15). Then check whether the live iOS version is still 1.0.0 (`version` field) and whether iOS `main` ships `ja` and `ko` in `CFBundleLocalizations` or the released build. If the iOS listing now says 15, use "Fifteen languages". Run again immediately before merge | store `version` and `currentVersionReleaseDate`, listing quote |
| V4 | No account, no ads, no tracking, offline | Read the privacy page and age-suitability page; confirm the phrases "no accounts", "no ads", "no analytics", "no tracking", "works offline" are still present and the "Last updated" date. If a phrase is gone, remove it from the bullet | page dates, quotes |
| V5 | Welsh excluded | `gh pr view 102 -R Lumoxia/Royal-Game-of-Ur-iOS` and `gh pr view 28 -R Lumoxia/lumoxia-web` states. If either has merged, do not add Welsh in this change: the count in the listings is the authority, and a merged-but-unreleased language is not shipped | PR states at read time |
| V6 | Voice and brand | `grep -inE "\b(we|our|us|team)\b" profile/README.md` returns nothing in the changed lines; no employer or job title added; no personal name added | grep output |

Rules for the pin:

- Dates are absolute (YYYY-MM-DD HH:MM GMT), not "today".
- If any value changed between the requirements run (2026-12-05) and the implementation run, the PR states both, and the text follows the newer value.
- Not verifiable from here and stated as such in the PR: installed binary behaviour, other storefronts, native-speaker review.

## 5. British Museum clause (claim C3)

Status: none of the sources read supports it (S6, S7, S8, S9 describe the first board as "Ur original"). The owner wrote the sentence, so it is probably right, but "probably" does not meet AC-1 and the issue's own bar ("matches the shipped apps").

Handling:

1. Default: ship without the clause. Bullet 1 is the "After" text in section 2, which needs no unverified claim.
2. If, before implementation, the owner confirms the Ur original is based on the British Museum board, restore it as: `- Fifteen board designs, including one based on the original board in the British Museum, plus twenty-four festive boards that appear on their festival and stay`. The PR then cites the owner's confirmation (date and where it was given) as the source for that clause.
3. If a source in the app repos can be found that states it (for example the in-app Rules or board description string for `boardUrOriginalDesc`), the implementer may use that string as the source instead of asking, and cites the file and key.
4. The PR description says which of these applied. It is never left implicit.

Consequence of the default: the profile loses a detail that the owner may value. That is cheap to put back and cheap to defend, whereas an unverifiable claim in a "facts refresh" is the failure the issue exists to prevent.

## 6. Alternatives considered

| Topic | Chosen | Rejected | Why rejected |
|-------|--------|----------|--------------|
| Board count wording | "Fifteen ..., plus twenty-four festive ..." | "Thirty-nine boards" | Blends the unlock ladder with festival boards; listings keep them apart |
| Board count wording | as above | Keep "Eleven" to match the site | False |
| Language wording | Per-platform counts | "Up to fifteen languages" | True but vague; the issue asks to confirm the count |
| Language wording | Per-platform counts | "Fifteen languages" | False for shipped iOS 1.0.0 |
| Language wording | Per-platform counts | Drop the number | Leaves the issue's first scope item unmet |
| Purchase wording | New fourth bullet | Fold into bullet 3 | Bullet 3 would carry five facts and read as a run-on; a separate bullet is easier to edit later |
| Purchase wording | Includes "also unlocks by playing" | Omit the free-unlock clause | Implies pay-to-play; site and policy stress the free route |
| Where Android is named | In bullet 3 (languages) | In the availability line (line 26) | Line 26 is #4's; editing it from #5 would create a conflict |
| Where Android is named | In bullet 3 | A separate "Platforms" bullet | Duplicates #4's availability line |
| Numbers as words or digits | Words ("Fifteen", "twenty-four") | Digits ("15", "24") | Matches the existing "Eleven", "Nine" style |
| Link the privacy page from the bullet | No link | Add "[privacy policy](...)" | #6 adds all four policy links to the Links section; linking here duplicates it |
| Fix the website too | No | Edit lumoxia-web | Different repo and issue; recommended as a follow-up (requirements Q6) |

## 7. Integration notes

`profile/README.md` is edited by three issues. Lines below are from `main` at d6bffdb; after another PR lands, match by text, not number.

This design (#5) touches exactly:

| Current line | Text | Action |
|--------------|------|--------|
| 22 | `- Eleven board designs, including ...` | Replace with new bullet 1 |
| 23 | `- Play a friend on one device, or play the computer` | Unchanged (shown for context only) |
| 24 | `- Nine languages. Works offline, ...` | Replace with new bullet 3 |
| after 24 | (blank line before the blockquote) | Insert one new line (bullet 4, purchase) between line 24 and the blank line 25 |

Net effect: lines 22 to 24 become four lines, so everything below shifts down by one line.

This design does not touch:

- Line 20 (intro sentence).
- Lines 9 and 10, the header badge block, and line 26, the blockquote: owned by #4 (badges). #5 does not depend on how #4 words line 26. Android is named in bullet 3 so #5 stands alone whichever order the PRs merge in.
- Lines 28 to 34 (Approach), 36 to 38 (About) and 40 to 44 (Links, owned by #6).
- Lines 1 to 7 and 46 to 50.

Overlap check against the other specs:

- #4 replaces lines 10 and 26 as whole lines and states it does not touch line 24 ("Nine languages") or the feature list; this design edits only lines 22 to 24, so the ranges do not overlap. Git will see them as separate hunks unless line 25 (blank) is also changed by #4; neither design changes it.
- #6 replaces lines 40 to 44. The one-line shift from #5's inserted bullet moves those lines by one; this is a clean rebase for either order, with no textual overlap.
- #4's availability line may say "iPhone, iPad and Android"; #5's bullet 3 also names those platforms in a different sentence. Mild repetition, accepted: each stands alone.
- Voice and brand: #4 and #6 require "Lumoxia.Art" in added marketing sentences. The four bullets here do not name the brand, so no spelling change is needed. If the implementer adds the brand to any bullet, it is written "Lumoxia.Art".

Merge order: none is required. Whoever merges second rebases on `main`; the expected conflict set is empty. If #4 lands first and rewrites line 26, only the "Resulting section" example in section 2 becomes out of date, not the edit.

## 8. Risks

- Staleness: the language line expires if iOS ships Japanese and Korean or when Welsh merges; mitigated by V3 at merge time and by the PR pin.
- Counting festive boards in Android code is easy to get wrong with grep (a one-line list); the design requires counting entries, and the store text agrees on 24.
- The iOS storefront list shows 14 codes while the listing text says 13; unresolved by design, recorded in the PR.
- "Free to play" is a store-level claim; if the app ever moves to a paid or subscription model the bullet must change (V2 catches it).
- The British Museum detail may be lost from the profile if the owner never confirms it.

## 9. Out of scope (unchanged from requirements)

Website edits, Welsh, store badges and availability line (#4), Links section (#6), Approach and About, listing text corrections, translations, tasks, implementation, commits, pushes and GitHub comments.
