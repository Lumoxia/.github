# Requirements: music, policy and community links in the profile

Spec phase 1 for [Lumoxia/.github#6](https://github.com/Lumoxia/.github/issues/6). Requirements only; no design or tasks yet.

## Introduction

The Links section of `profile/README.md` (lines 40-44) lists three links: the website, Patreon and GitHub. The Royal Game of Ur has launched and lumoxia.art now carries more public pages. This change adds the music (owner's ruling: every store where it is available, for both albums, "Bronze and Hide" and the festive album "Gold Ribbon on Fir"), the four policy and help pages, and the Instagram and X pages (confirmed by the owner on 2026-12-05), while keeping the section short and in plain prose or a compact list.

Voice: Lumoxia is a solo studio. No "we", "our" or "team", and no employer or job-title information. In marketing text the brand is written "Lumoxia.Art". Links are hyperlinks on descriptive text, not raw URLs.

## Verified facts (checked 2026-12-05)

Collected from the live site with curl (`-sL`, final status code). The homepage footer links Terms and Age Suitability; Privacy and Support are linked from every policy page's navigation, appear in the sitemap and the site's pages, and the homepage itself has no Instagram or X link (0 matches for "instagram"). The owner supplied the Instagram and X URLs on 2026-12-05; both returned 200 with curl (browser user agent) when rechecked.

| Label | URL | Status | Source |
|---|---|---|---|
| Privacy | https://lumoxia.art/royal-game-of-ur/privacy/ | 200 | policy-page navigation and sitemap.xml on lumoxia.art |
| Terms of Service | https://lumoxia.art/royal-game-of-ur/terms/ | 200 | homepage `href="royal-game-of-ur/terms/"` |
| Support | https://lumoxia.art/royal-game-of-ur/support/ | 200 | policy-page navigation and sitemap.xml on lumoxia.art |
| Age Suitability | https://lumoxia.art/royal-game-of-ur/age-suitability/ | 200 | homepage `href="royal-game-of-ur/age-suitability/"` |
| Patreon (existing, keep) | https://www.patreon.com/lumoxia_art | 200 | homepage and current README |
| Website (existing, keep) | https://lumoxia.art | 200 | current README |
| GitHub (existing, keep) | https://github.com/Lumoxia | not re-checked | homepage and current README |
| Instagram | https://www.instagram.com/lumoxia.art/ | 200 | owner's instruction dated 2026-12-05 (not linked from lumoxia.art) |
| X | https://x.com/lumoxia_art | 200 | owner's instruction dated 2026-12-05 (not linked from lumoxia.art) |

Notes: Instagram and X are not linked from lumoxia.art, so the "match the URLs on lumoxia.art" check for them is replaced by the owner's instruction. Instagram and X can return 200 to curl for pages that show a login wall or an error page to visitors, so open both once in a browser before merge.

Other notes: `https://lumoxia.art/royal-game-of-ur/` (no page) returns 404, so the product has no landing page at that path and must not be linked.

### Music stores (checked 2026-12-05, `curl -sL -A "Mozilla/5.0"`, final status)

Source for Bronze and Hide: the `#music` section of https://lumoxia.art (`index.html` in Lumoxia/lumoxia-web, added by PR #20, merged 2026-10-31). The site lists six stores, each with an `aria-label` "Listen to Bronze and Hide on <store>".

| Album | Store | URL | Status | Source |
|---|---|---|---|---|
| Bronze and Hide | Apple Music | https://music.apple.com/us/album/bronze-and-hide-from-the-royal-game-of-ur-world-edition/6827675162 | 200 | lumoxia.art `#music` |
| Bronze and Hide | Spotify | https://open.spotify.com/album/3591BC0EX4SsGEkS4cTac6 | 200 | lumoxia.art `#music` |
| Bronze and Hide | Amazon Music (UK store) | https://music.amazon.co.uk/albums/B0HPHDCLP1 | 200 | lumoxia.art `#music` |
| Bronze and Hide | Deezer | https://www.deezer.com/en/album/1132172601 | 200 | lumoxia.art `#music` |
| Bronze and Hide | YouTube | https://www.youtube.com/watch?v=C2Y9CObyl18&list=OLAK5uy_kZqkdtaxOQ-6__bOQfdZhl1vRiU-P_OhA | 200 | lumoxia.art `#music` |
| Bronze and Hide | Tidal | https://tidal.com/album/573680338 | 200 | lumoxia.art `#music` |

Gold Ribbon on Fir: lumoxia.art does not list it (the `#music` section, `index.html` and `assets/music/README.md` in Lumoxia/lumoxia-web name Bronze and Hide only; GitHub code search across the organisation found nothing). That mismatch is parked, not in scope for this issue. The store links below were located in a real browser on 2026-12-05 (nothing logged in, bought, saved or submitted), starting from the Spotify URL the owner supplied.

Reference album (Spotify page, read in the browser): "Gold Ribbons on Fir (From "The Royal Game of Ur World Edition" - Festive Tracks)", artist Giorgio Orsi, released 26 October 2026, 25 songs, 1 hr 13 min, label line "© / ℗ 2026 Lumoxia.art", first track "Gold Ribbons on Fir", last track "A Feast for the Crown". The UPC was not shown on any public page. A link is accepted only when the store's album page shows the same title, artist and the same 25 tracks in the same order.

| Album | Store | URL | Status | How it was matched |
|---|---|---|---|---|
| Gold Ribbon on Fir | Apple Music | https://music.apple.com/us/album/gold-ribbons-on-fir-from-the-royal-game-of-ur/6827674541 | 200 | store search for artist and title, then the album page: same title, artist, 25 songs, same track order |
| Gold Ribbon on Fir | Spotify | https://open.spotify.com/album/4wx38uN5KqVOQ8VumAmhCd | 200 | supplied by the owner; reference page, read in the browser |
| Gold Ribbon on Fir | Amazon Music (UK store) | https://music.amazon.co.uk/albums/B0HPH1BXRP | 200 | search on music.amazon.co.uk, then the album page: same title, artist, 25 songs, same track order, 26 Oct 2026 |
| Gold Ribbon on Fir | Deezer | https://www.deezer.com/en/album/1132172641 | 200 | search on deezer.com, then the album page: same title, artist, 25 tracks, same order, 26/10/2026 |
| Gold Ribbon on Fir | YouTube | https://www.youtube.com/watch?v=t9_UGeoSsRg&list=OLAK5uy_lf7ggvxhI3i-ebv8onflwY9Ks-ANgxiC4 | 200 | YouTube search, the track video "Gold Ribbons on Fir" ("Provided to YouTube by Catapult Reservatory, LLC"), whose album link is this playlist titled as the album, "25 songs"; same pattern as the Bronze and Hide link on the site |
| Gold Ribbon on Fir | Tidal | https://tidal.com/album/573680370 | 200 | Tidal search is behind a bot check (not attempted past it); instead opened the Bronze and Hide album page, followed its artist link (Giorgio Orsi) to the artist page, which lists both albums, and opened the festive album page; title and artist match, the track list includes the same tracks (for example "Under the Frozen Ridge"); track count and order were not read on this page |

Tidal redirects to `https://tidal.com/album/gold-ribbons-on-fir-from-the-royal-game-of-ur-world-edition/573680370`; the short form follows the site's Bronze and Hide Tidal link style. No further store was searched or found beyond these six.

## User stories

1. As a listener who finds the Lumoxia.Art GitHub organisation, I want to see both albums, Bronze and Hide and the festive Gold Ribbon on Fir, with a link for every store that carries them, so that I can hear the music on the service I already use.
2. As a player or parent, I want links to the Privacy, Terms, Age Suitability and Support pages, so that I can check how the game treats my data and get help without searching the site.
3. As a supporter, I want the Patreon link to stay, so that I can keep backing the studio.
4. As a follower of Lumoxia.Art, I want links to its Instagram and X pages, so that I can follow news and new art there.
5. As the owner, I want only the social URLs I supplied on 2026-12-05 to appear, so that the profile never points to a page I have not approved.
6. As a visitor, I want the Links section to stay short and readable, so that I can find what I need at a glance.

## Acceptance criteria (EARS)

1. WHEN the profile README is rendered THEN the Links section SHALL name the album Bronze and Hide and link every store the website lists for it (Apple Music, Spotify, Amazon Music, Deezer, YouTube, Tidal), using the URLs in the music table, which match lumoxia.art.
1a. THE Links section SHALL name the festive album Gold Ribbon on Fir and link every store that carries it, using only URLs the owner has supplied and that return 200.
1b. IF a store URL for Gold Ribbon on Fir has not been supplied or does not return 200, THEN the section SHALL NOT include an invented or guessed link for it; the change SHALL be held (or the album named without links only if the owner says so) and the owner asked (see Open questions).
1c. THE two albums SHALL be presented in the same layout, Bronze and Hide first, with stores in the same order for both.
2. WHEN the profile README is rendered THEN the Links section SHALL contain hyperlinks to the Privacy, Terms of Service, Support and Age Suitability pages at the URLs in the table above.
3. THE Links section SHALL keep the existing website, Patreon and GitHub links unchanged.
4. THE link text SHALL describe the destination (for example "Bronze and Hide on Spotify"), and no raw URL SHALL appear as visible text except where the existing website, Patreon and GitHub entries already show one.
5. WHEN each linked URL is requested with curl THEN it SHALL resolve with a 200 status after redirects, and each website-sourced URL SHALL match the one currently published on lumoxia.art.
6. WHEN the profile README is rendered THEN the Links section SHALL contain a hyperlink to Instagram at `https://www.instagram.com/lumoxia.art/` and a hyperlink to X at `https://x.com/lumoxia_art`, with descriptive link text (for example "Lumoxia.Art on Instagram").
7. THE Instagram and X URLs SHALL be exactly the ones the owner supplied on 2026-12-05; IF either URL stops returning 200 before merge THEN the change SHALL be held and the owner asked, not silently dropped.
8. THE Links section SHALL stay compact: no more than four groups, each a short list or one sentence (no table, no badges).
9. THE text added SHALL be in the solo-studio voice: no "we", "our" or "team", and no employer or job-title information; the brand SHALL be written "Lumoxia.Art" in any added marketing sentence.
10. THE change SHALL NOT edit any README section other than Links (see Shared artifact).

## Decisions

| # | Decision | Recommended | Alternatives |
|---|---|---|---|
| D1 | Format | Grouped list, one bullet per group. In the Music group, one line per album with its store links inline after the album name ("Bronze and Hide: Apple Music, Spotify, ..."); other groups one bullet each (about six bullets, scales to more stores without widening) | A compact markdown table, albums as rows and stores as columns (clear for 2 x 6 but heavy, breaks on narrow phones, and AC 8 says no table); one bullet per link (about 20 lines); one prose paragraph |
| D2 | Grouping | Four groups: Studio (Website, GitHub), Music (one line per album), Social (Instagram, X, Patreon), The Royal Game of Ur (Support, Privacy, Terms, Age Suitability). The Music group is written as two bullets (one per album) | Two groups; one flat list; Patreon in its own "Support the studio" group |
| D3 | Order | Studio, Music, Social, The Royal Game of Ur; Music: Bronze and Hide, then Gold Ribbon on Fir; stores in the site's order (Apple Music, Spotify, Amazon Music, Deezer, YouTube, Tidal) for both; inside Social: Instagram, X, Patreon; inside the game group: Support, Privacy, Terms, Age Suitability (most-used first) | Order as in the issue text; alphabetical stores; Spotify first |
| D4 | Policy group label | "The Royal Game of Ur" (the pages live under `/royal-game-of-ur/`) | "Policies"; "Help and legal" |
| D5 | Link text style | Bold descriptive text, matching the existing `**[text](url)**` pattern | Plain links |
| D6 | Locale | Link the default English pages (no language prefix); the site handles language switching | Link per-language pages |

## Open questions

1. RESOLVED (owner, 2026-12-05): include both Instagram (`https://www.instagram.com/lumoxia.art/`) and X (`https://x.com/lumoxia_art`) in the Links section. They are not linked from lumoxia.art; the owner's instruction is the source.
2. RESOLVED (owner): list every store, not only Spotify, and cover both albums. Store URLs are used exactly as the site publishes them (no `?si=` share parameters).
3. RESOLVED by evidence (2026-12-05): the festive album is on all six stores. The six links are in the music table with status 200 and how each was matched. Remaining caveats: the UPC was not visible so identity rests on title, artist, track list and release date; the Tidal match did not read the full track list (see its row). Recommended: the owner glances at the Tidal link before merge. No store was found where the album is missing, and no further store was discovered.
3a. RESOLVED by evidence: every store titles the album "Gold Ribbons on Fir" (plural) with the suffix `(From "The Royal Game of Ur World Edition") [Festive Tracks]`. The owner wrote "Gold Ribbon on Fir". Recommended: use the published title "Gold Ribbons on Fir" in the profile; the owner confirms. The requirement text elsewhere says "Gold Ribbon on Fir" as the owner's working name and should be read as this title.
3b. Amazon Music link is the UK store (`music.amazon.co.uk`), as the site uses it. Recommended: keep it identical to the site; revisit with the site if a regional-neutral link is chosen (site change, not this issue).
4. Privacy and Support are not in the homepage footer, only on the policy pages. Is that intentional? Recommended: leave as is; link them anyway since all four pages are public and live.
5. Should the pages be checked again just before merge? Recommended: yes; rerun the curl check on the final URLs and record status codes in the PR, and open Instagram and X once in a browser.
6. Should lumoxia.art also link Instagram and X so the site and profile agree? Recommended: yes, as a separate change in the website repo; not part of this issue.

## Out of scope

- Social accounts other than Instagram, X and Patreon.
- Adding Instagram and X to lumoxia.art (Open question 6).
- Albums other than Bronze and Hide and Gold Ribbon on Fir, and stores not carrying either.
- The website not listing Gold Ribbon on Fir (parked mismatch): adding the festive album to the `#music` section of lumoxia.art is a separate change in Lumoxia/lumoxia-web.
- Editing any README section other than Links, including the badge "coming soon", the "Nine languages" line and "Coming soon to iPhone and iPad" note, even though the site now links the App Store and Google Play. These are separate issues.
- Org avatar, social previews, `profile/mark.png`, and any change to lumoxia.art itself.
- A design or tasks document (later phases).

## Shared artifact

Workers for issues #4 and #5 also edit `profile/README.md`. This issue touches only:

- `## Links` and its bullet list, currently lines 40-44 of `profile/README.md` (website, Patreon, GitHub bullets); the four-group layout (about six bullets, with the two album lines in Music) replaces those three bullets within these lines and nothing else; the Links section grows by a few lines, so line numbers below it shift. Lines 1-39 (header, badges, Product, Approach, About) and lines 46-50 (footer) are not touched.

To limit merge conflicts, keep edits inside those lines, do not reflow other sections, and rebase on `main` before the final diff.
