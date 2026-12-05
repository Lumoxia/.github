# Requirements: Refresh the Royal Game of Ur section with launched-app facts

Spec phase 1 of 3 (requirements). Issue: Lumoxia/.github#5. Related: #4 (store badges), #6 (links section).
Facts were read live on 2026-12-05 13:00 to 13:20 GMT. Re-verify at implementation time; the apps and site are still moving.

## 1. Context

`profile/README.md` has a "The Royal Game of Ur" section (lines 18 to 26) written before launch. Both apps are now live. The section says eleven boards and nine languages, never mentions Android or the optional purchase, and still says "Coming soon". Issue #5 asks that every factual claim match the shipped apps, with a source for each noted in the PR.

Headline finding: **the profile and the live website both understate the apps.** "Eleven boards" and "nine languages" match neither store listing nor the code. The website copy is also stale, so the website cannot be the sole source of truth for this issue. Fixing the website is out of scope here (see section 8).

## 2. User stories

- US-1. As a visitor to the Lumoxia GitHub profile, I want the game section to say what the shipped game contains (boards, languages, platforms), so I can decide whether to download it.
- US-2. As a visitor, I want to know there is one optional purchase and that the game is fully playable without it, so I am not surprised after install.
- US-3. As a privacy-minded visitor, I want "no account, no ads, no tracking" only if the privacy policy backs it, so the claim can be trusted.
- US-4. As an Android user, I want the section to say the game is on Android, not only iPhone and iPad.
- US-5. As the studio owner, I want each claim traceable to a source in the PR, so a later edit can be re-checked quickly.
- US-6. As the studio owner, I want the section to keep the solo-studio voice and the brand written as Lumoxia.Art in marketing text.

## 3. Acceptance criteria (EARS)

- AC-1. WHEN the section states a board count, THE section SHALL use the value verified in section 5 (claim C2) for the shipped apps, and SHALL NOT say "eleven".
- AC-2. WHEN the section states a language count, THE section SHALL use the iOS app's supported languages (`CFBundleLocalizations` and the language picker on iOS `main`, 16 including Welsh) for iPhone and iPad and the Android app's `locales_config.xml` (15) for Android, per decision D2 as revised by the owner ruling of 2026-12-05, and SHALL NOT say "nine".
- AC-3. WHERE Welsh (cy) is in the iOS app but not in the App Store release, or not yet in the Android app, THE section SHALL count it for iOS, SHALL say plainly that it arrives in the next update (iPhone and iPad) or is coming soon (Android), and SHALL NOT imply a store release that does not exist.
- AC-4. THE section SHALL mention the optional one-time purchase that opens every board and stone colour, and SHALL state that boards and colours also unlock by playing.
- AC-5. WHILE the privacy policy states no accounts, no ads, no analytics and no tracking, THE section MAY keep "no account, no ads and no tracking"; IF the policy changes, THEN the claim SHALL be removed or rewritten.
- AC-6. THE section SHALL name Android alongside iPhone and iPad wherever it names platforms.
- AC-7. THE section SHALL contain no "coming soon" or "not in the App Store" wording (the line is owned by #4; see section 7).
- AC-8. THE section SHALL use "we", "our" or "team" nowhere, SHALL name no employer or job title, and SHALL write the brand as "Lumoxia.Art" in marketing text.
- AC-9. THE section SHALL NOT add a personal name beyond the existing About line.
- AC-10. WHEN the PR is opened, THE PR description SHALL list each changed claim with its verified value and source (the section 5 table, trimmed to changed rows), and SHALL pin the verification date and the app versions or commits checked.
- AC-11. THE change SHALL edit only the lines named in section 7 ("Shared artifact").

## 4. Sources checked

| Id | Source | What it gave |
|----|--------|--------------|
| S1 | https://lumoxia.art (home, "game" section) | "Eleven board designs", "Nine languages", no account/ads/tracking, optional one-time purchase, "Now on iOS and Android" |
| S2 | https://lumoxia.art/royal-game-of-ur/privacy/ (updated 3 Nov 2026) | No accounts, no ads, no analytics, no tracking, works offline; one optional purchase unlocks every board and stone colour; boards/colours also unlock by playing; no subscription |
| S3 | https://lumoxia.art/royal-game-of-ur/support/ (25 Oct 2026) | "lists the eleven board designs"; same purchase and free-unlock wording |
| S4 | https://lumoxia.art/royal-game-of-ur/age-suitability/ (3 Nov 2026) | "for iOS and Android"; no accounts, no ads, no tracking; one optional one-time purchase |
| S5 | https://lumoxia.art/royal-game-of-ur/terms/ (20 Nov 2026) | Purchase is optional, not a subscription, can be unlocked free by playing |
| S6 | App Store listing id6829337933, via iTunes lookup API | Version 1.0.0 released 2026-11-20; price 0.0; 14 storefront language codes (no Tagalog); description "15 standard boards and 24 holiday boards", "13 languages supported", "no accounts, no ads, no tracking, and no data collection", one-time purchase unlocks every board and colour |
| S7 | Google Play listing art.lumoxia.royalgameofur (page HTML) | "15 board designs", "15 boards and every stone color" purchase, "15 languages, now including Japanese and Korean", language list with Tagalog |
| S8 | Lumoxia/Royal-Game-of-Ur-iOS `main` at cffe22ed (2026-11-01): `BoardDesigns.swift`, `FestiveBoards.swift`, `Localizable.xcstrings`, `ios/STORE/metadata.md` | 15 standard designs; 24 festive designs; catalog has en + 14 translations (ar, de, es, fil, fr, he, hi, it, ja, ko, pt, ru, tr, zh) = 15; store metadata still says thirteen (no ja/ko) |
| S9 | Lumoxia/Royal-Game-of-Ur-Android `main` at 376212b9 (2026-11-21): `BoardDesigns.kt` (15), `FestiveBoards.kt`, `locales_config.xml` (15 locales), `STORE/metadata.md` | 15 boards, 24 festive boards, 15 languages "(Japanese and Korean since PR #57)" |
| S10 | `gh pr view` iOS #102 and lumoxia-web #28 | Both OPEN (Welsh); iOS #102 is a draft |
| S11 | `gh issue view 4` / `5` on Lumoxia/.github | Scope and store URLs |

Not checked: the installed binaries (only listings and `main` source); a native-speaker pass on any language; the Android 24 festive count beyond the store text (the Kotlin file has the list on one line that was counted as 1 match by grep, so the 24 is taken from the Play and metadata text, S7 and S9); the other storefront regions.

## 5. Claim-by-claim table

| # | Current text (README) | Verified value | Source | Verdict |
|---|---|---|---|---|
| C1 | "Coming soon to iPhone and iPad. It is not in the App Store yet." (line 26) | Live on App Store (v1.0.0, 2026-11-20) and Google Play | S6, S7, S1 | False. Owned by #4 |
| C2 | "Eleven board designs, including one based on the original board in the British Museum" (line 22) | 15 standard board designs, plus 24 festive boards that appear on their festival and stay, so 39 in all. The Ur original is the first board | S6, S7, S8, S9 | False. Site (S1, S3) is also stale at eleven |
| C3 | "including one based on the original board in the British Museum" | The first board is "Ur original" (`ur-original`). The listings and metadata do not mention the British Museum | S8, S9 (BoardDesigns) | Unverified in sources read; see Q3 |
| C4 | "Play a friend on one device, or play the computer" | Both: "Single Player" and "2 Players"; no online multiplayer | S3, S4, S6 | True |
| C5 | "Nine languages" (line 24) | Android: 15 (S7, S9). iOS: store listing says 13 (S6, shipped 1.0.0); iOS `main` already has 15 but has not shipped (metadata still says thirteen, S8) | S6, S7, S8, S9 | False. Platform-dependent; see D2 |
| C6 | "Works offline" | "the game works offline"; the store only needs a connection to buy or restore | S2, S3, S6 | True |
| C7 | "no account" | "no accounts, and no sign-in of any kind" | S2, S4, S6 | True |
| C8 | "no ads" | "no ads" | S2, S4, S6 | True |
| C9 | "no tracking" | "does not track you across other apps or websites"; no analytics, no crash reporting | S2 | True. Note S2 also says "does not collect any data about you" |
| C10 | (absent) optional purchase | One optional, one-time purchase opens every board and stone colour; not a subscription; boards and colours also unlock free by playing; first five boards, festive boards and two stone styles free | S2, S5, S6, S7 | Missing; add (AC-4) |
| C11 | (absent) Android | Android on Google Play, package `art.lumoxia.royalgameofur` | S7, S4 | Missing; add (AC-6) |
| C12 | "One of the oldest known board games, played in Mesopotamia about 4,500 years ago. This version has new art and simple rules." (line 20) | "more than 4,500 years ago" in both listings; "about 4,500" is compatible | S6, S7 | True, no change needed |
| C13 | Welsh | In iOS `main` (iOS #102 and web #28 merged); not in the App Store 1.0.0 release; no Android PR yet | S10 | Counted for iOS, marked "arriving in the next update" (AC-3, owner ruling 2026-12-05) |

## 6. Decisions

Each has a recommendation; the owner can overrule.

- **D1. How to state the board count.**
  - Recommended: "Fifteen board designs, plus 24 festive boards that appear on their festival and stay". Matches both listings word for word in substance and keeps the British Museum clause only if Q3 is confirmed.
  - Alt A: "Thirty-nine boards". Shorter, but blends two different things (a ladder of 15 and festival boards).
  - Alt B: Keep "Eleven" to match the website. Rejected: false.
- **D2. How to state the language count when platforms differ (13 on iOS, 15 on Android).**
  - SUPERSEDED by the owner ruling of 2026-12-05: the app's supported languages, not the App Store listing text, are the source of truth for iOS. Wording: "Sixteen languages on iPhone and iPad, with Welsh arriving in the next update, and fifteen on Android, with Welsh coming soon." The App Store listing (13 in the text, 14 codes, version 1.0.0) lags the app; Android has no Welsh PR or branch yet. Alternative if the owner prefers to state only what is shipped: "Fifteen languages on iPhone and iPad and on Android, with Welsh coming soon to both". Earlier text, kept as history: "Thirteen languages on iPhone and iPad, fifteen on Android".
  - Alt A: "Up to fifteen languages". Short and true, but vague.
  - Alt B: "Fifteen languages". True only for Android and iOS `main`, not for the shipped iOS 1.0.0. Rejected unless iOS has shipped by then.
  - Alt C: Drop the number and list nothing. Rejected: the issue asks to confirm the count.
- **D3. Privacy line.** Recommended: keep "no account, no ads and no tracking" (supported by S2 and S4) and link nothing new. Alt: link the privacy policy page. Not needed for the issue.
- **D4. Purchase wording.** Recommended: "One optional, one-time purchase unlocks every board and stone colour; everything also unlocks by playing". Alt: omit the free-unlock clause (shorter, but the site and policy both stress it, and omitting it implies pay-to-play).
- **D5. Platform wording.** Recommended: "iPhone, iPad and Android" (matches the issue and #4's availability line). Alt: "iOS and Android" as the site does. Either is accurate; the first is friendlier on a profile.
- **D6. Source of truth.** Recommended: treat the store listings and app code as authoritative, and the website as a lagging copy. Alt: treat the website as authoritative. Rejected: it is stale (S1, S3).

## 7. Shared artifact: `profile/README.md`

Workers for #4 and #6 also edit this file. Line numbers are from the current `main`; match by text, not number, after other PRs land.

This issue (#5) touches only:

- Section "The Royal Game of Ur", the three bullets (lines 22 to 24): the board bullet, the "Play a friend..." bullet (unchanged unless wording is merged), and the "Nine languages. Works offline, with no account, no ads and no tracking" bullet, which also gains the purchase and Android/platform facts.
- Optionally the intro sentence (line 20) only if C12 wording is reopened; recommended no change.

This issue does not touch:

- The header badge block (lines 9 to 10, "coming soon" shields badge). Owned by #4.
- The blockquote "Coming soon to iPhone and iPad..." (line 26). Owned by #4 (it becomes the availability line). #5 relies on that line to carry the platform sentence; to avoid a conflict, #5 puts platform facts (Android) only in the bullets, not in line 26.
- "Approach", "About" (line 38) and the "Links" section (lines 40 to 44, owned by #6).

Merge order: if #4 lands first, rebase #5 on it; the line ranges above do not overlap, so conflicts should be limited to adjacent-line context.

## 8. Out of scope

- Editing the website (lumoxia-web). Its "Eleven board designs" and "Nine languages" are stale and need their own issue; recommend filing one.
- Welsh (cy) in any form, until iOS #102 and web #28 merge (AC-3).
- Store badges and the availability line (#4); the Links section (#6).
- The "Approach" and "About" sections, the logo, colours, and the Patreon link.
- Correcting the iOS App Store listing text (it says 13 languages; the code has 15 on `main`) and the stale iOS `metadata.md`.
- Translating or reviewing any language.
- Design and tasks documents; implementation; commits; pushes; GitHub comments.

## 9. Open questions (with recommended answers)

- Q1. Which language wording should ship, given iOS 13 and Android 15? Recommended: D2 (name each platform). Re-check before merging whether an iOS update with Japanese and Korean is live.
- Q2. Is "39 boards" or "15 plus 24 festive" the better phrasing? Recommended: "15 plus 24 festive" (D1), since the festive boards are not part of the unlock ladder.
- Q3. Is the British Museum clause true? None of the sources read mentions it. Recommended: keep it only if the owner confirms the Ur original is based on the British Museum board (the owner wrote it, so likely yes, but not verified); otherwise drop the clause. The PR should record the answer.
- Q4. Should the Welsh count be anticipated ("sixteen soon")? Recommended: no. Add Welsh in a later change once both PRs merge.
- Q5. Should the profile say "free to play"? The stores say the app is free (price 0.0) with an optional purchase. Recommended: yes if D4 is accepted, as "free to play" appears in the store metadata (S8); otherwise omit.
- Q6. Should a follow-up issue be filed for the stale website claims? Recommended: yes, to lumoxia-web, after this PR.
