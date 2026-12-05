# Design: music, policy and community links in the profile

Spec phase 2 for [Lumoxia/.github#6](https://github.com/Lumoxia/.github/issues/6). Builds on the approved `requirements.md` in this folder. No tasks here; `tasks.md` is the next phase.

## Overview

Replace the three-bullet Links section of `profile/README.md` (lines 40-44, `## Links` plus its list) with four short group bullets: Studio, Music (two album lines), Social and The Royal Game of Ur. Pure Markdown, no HTML, no images, no new files. Voice: solo studio, no "we", "our" or "team", no employer information; the brand is written "Lumoxia.Art" in the added prose. Links sit on descriptive text.

Scope check against the other two specs in `.kiro/specs/`: #4 (`profile-live-store-badges`) edits README lines 10 and 26 and may add badge image files; #5 (`profile-game-facts-refresh`) rewrites the game section, lines 18-26. This design edits neither; it adds no store badges and no game facts, only links (see Integration notes).

## Final markup (exact)

Replaces lines 40-44 (the `## Links` heading, the blank line and the three bullets). Blank line before and after, as today.

```markdown
## Links

- **Studio:** [Website](https://lumoxia.art) · [GitHub](https://github.com/Lumoxia)
- **Music, Bronze and Hide:** [Apple Music](https://music.apple.com/us/album/bronze-and-hide-from-the-royal-game-of-ur-world-edition/6827675162) · [Spotify](https://open.spotify.com/album/3591BC0EX4SsGEkS4cTac6) · [Amazon Music](https://music.amazon.co.uk/albums/B0HPHDCLP1) · [Deezer](https://www.deezer.com/en/album/1132172601) · [YouTube](https://www.youtube.com/watch?v=C2Y9CObyl18&list=OLAK5uy_kZqkdtaxOQ-6__bOQfdZhl1vRiU-P_OhA) · [Tidal](https://tidal.com/album/573680338)
- **Music, Gold Ribbons on Fir (festive):** [Apple Music](https://music.apple.com/us/album/gold-ribbons-on-fir-from-the-royal-game-of-ur/6827674541) · [Spotify](https://open.spotify.com/album/4wx38uN5KqVOQ8VumAmhCd) · [Amazon Music](https://music.amazon.co.uk/albums/B0HPH1BXRP) · [Deezer](https://www.deezer.com/en/album/1132172641) · [YouTube](https://www.youtube.com/watch?v=t9_UGeoSsRg&list=OLAK5uy_lf7ggvxhI3i-ebv8onflwY9Ks-ANgxiC4) · [Tidal](https://tidal.com/album/573680370)
- **Follow Lumoxia.Art:** [Instagram](https://www.instagram.com/lumoxia.art/) · [X](https://x.com/lumoxia_art) · [Patreon](https://www.patreon.com/lumoxia_art)
- **The Royal Game of Ur:** [Support](https://lumoxia.art/royal-game-of-ur/support/) · [Privacy](https://lumoxia.art/royal-game-of-ur/privacy/) · [Terms of Service](https://lumoxia.art/royal-game-of-ur/terms/) · [Age Suitability](https://lumoxia.art/royal-game-of-ur/age-suitability/)
```

Notes on the markup:

- Six bullets, each one source line; the two album bullets are the Music group, in the same store order (Apple Music, Spotify, Amazon Music, Deezer, YouTube, Tidal), Bronze and Hide first (requirements AC 1, 1a, 1c, D3).
- The existing website, Patreon and GitHub links are kept (AC 3). Their visible text changes from the bold `lumoxia.art`, `patreon.com/lumoxia_art` and `github.com/Lumoxia` to descriptive names ("Website", "Patreon", "GitHub"), which AC 4 prefers. Same destinations. The owner can overrule this and keep the bold URL-style text (item 3 below).
- The group labels are bold text, not links; link text is only the store or page name, with the album and group named in the label before it. This keeps each line short and avoids repeating the album title six times.
- Every URL is the exact one in the requirements tables. The YouTube URLs contain `&`; in a Markdown link destination a bare `&` is valid and GitHub renders it, so no `&amp;` is used.
- "Amazon Music" links the UK store (`music.amazon.co.uk`), identical to lumoxia.art.
- The separator is a middle dot with spaces (` · `, U+00B7). It is plain text, wraps cleanly on narrow screens and needs no HTML. A plain ASCII fallback is a pipe or a comma if the owner dislikes the dot.

### Items for the owner to overrule

1. **Album title spelling.** Every store publishes "Gold Ribbons on Fir" (plural), with the suffix `(From "The Royal Game of Ur World Edition") [Festive Tracks]`. The owner wrote "Gold Ribbon on Fir". This design uses the published plural spelling because the profile should match what a listener sees on the stores. To overrule, change the one label in the festive album bullet; no other line depends on it.
2. **Suffix omitted.** The long store suffix is left out for brevity; "(festive)" is added as a plain cue. Overrule if the exact full store title is wanted.
3. **Link text for the existing three links.** Descriptive names instead of the bold URL-style text (above).
4. **Group label "Follow Lumoxia.Art".** Patreon sits under it although it is a support link, not only a follow link. The alternative is a separate "Support" label; the requirements' D2 put Patreon in Social.

### Re-verification flag: Tidal for the festive album

The Tidal link for the festive album, `https://tidal.com/album/573680370`, rests on a weaker match than the other five stores. At requirements time Tidal's search was behind a bot check, so the album was reached through Bronze and Hide's artist page; title and artist matched and one track ("Under the Frozen Ridge") was seen, but the 25-track count and order were not read. At implementation, before committing, open the page in a browser and confirm: title "Gold Ribbons on Fir ... [Festive Tracks]", artist Giorgio Orsi, 25 tracks, first track "Gold Ribbons on Fir", last "A Feast for the Crown", 26 October 2026. If it fails, drop only the Tidal entry from that bullet and tell the owner; do not substitute a guessed URL. The Instagram and X pages should also be opened once in a browser (a 200 can hide a login wall; requirements AC 7).

## Link checking

Run at implementation and again right before merge. Each URL is extracted from the changed README lines and requested once:

```sh
curl -sL -A "Mozilla/5.0" -o /dev/null -w '%{http_code} %{url_effective}\n' "<url>"
```

- `-L` follows redirects; `-A "Mozilla/5.0"` is needed because some stores answer other clients differently; the final status is what counts.
- Pass: 200 for every URL. Anything else blocks the change and goes to the owner (Instagram and X: requirements AC 7; stores: do not delete or replace silently).
- Record the result in the PR description as a table: label, URL, status, date. The requirements URL tables are the reference for the expected URLs; a diff of the README links against those tables is the second check (every URL in the README appears in the tables, and every table row appears in the README).
- The website-sourced URLs (Bronze and Hide stores, four policy pages) are also compared with the live lumoxia.art `href`s, so the profile matches the site (AC 5).
- Not automated further: this is a one-off check on a short list, no CI job or script is added. `shortcut: manual curl loop, upgrade to a scheduled link check if the list grows past about twenty links or stores change often.`

## GitHub Markdown rendering constraints

- The README is rendered by GitHub on the organisation profile. Plain Markdown links, bold text and bullet lists render as expected; no HTML or raw URLs are needed.
- Long bullets wrap; there is no table or fixed width, so narrow phone screens show a wrapped bullet instead of horizontal scroll (the reason a table was rejected).
- Links to external sites open in the same tab; GitHub strips `target` attributes, so none are used.
- Parentheses or `&` in URLs: only the YouTube URLs have `&`, which is safe. No URL contains a literal space or an unbalanced `)`. The Apple Music Bronze and Hide URL contains hyphens only.
- The profile README is also shown inside the centred header's `div` only for lines 1-12; the Links section is outside any `div`, so Markdown renders normally there. Keep the blank lines around the list.
- Images such as store badges are not used here, which avoids GitHub's Camo proxy issues described for the logo.

## Alternatives considered

| Option | Why not chosen |
|---|---|
| Table with albums as rows and stores as columns | Clear, but wide on phones, heavy for a short section, and requirements AC 8 says no table |
| One bullet per link (about 20 lines) | Long; buries the existing Patreon and website links |
| Prose paragraph per group | Harder to scan for store links; wraps unpredictably |
| Store logos or badges as images | Needs committed image files and brand-guideline checks; out of scope (and #4 owns badge work) |
| Per-language policy pages | The site switches language itself; requirements D6 chose the default English URLs |
| Only Spotify for each album | Overruled by the owner: list all stores for both albums |
| Link only the album, not each store | The owner asked for every store |
| Collapsible `<details>` for the stores | Hides links, adds HTML, needs a click; the lists are short enough to show |

## Integration notes

`profile/README.md` is shared with #4 and #5. This design touches only:

- `## Links` heading and the list under it: currently lines 40-44 (heading at 40, blank at 41, three bullets at 42-44). They are replaced by the heading, a blank line and six bullets, a net growth of three lines. Lines 45-50 (blank line, `<div align="center">` footer block) are unchanged but move down by three.
- Not touched by this design: lines 1-12 (header block, including line 9 Website badge and line 10, owned by #4), lines 16-26 (intro and the game section, including line 26, owned by #4, and the facts in lines 18-26, owned by #5), lines 28-34 (Approach), lines 36-38 (About), the footer.

Conflict risk and merge order:

- #4 replaces lines 10 and 26 as whole lines; #5 rewrites lines 18-26. Neither overlaps lines 40-44, so Git should merge cleanly in any order unless a branch reflows the file.
- Line numbers shift if #4 adds badge lines in the header (it replaces one badge line with at least two) or #5 changes the length of the game section. Whoever merges last should locate the section by its `## Links` heading, not by line number.
- To limit conflicts: implement on a branch from the current `main`, edit only the `## Links` block, rebase on `main` before opening the diff, and re-run the link check after the rebase.
- Two things this design deliberately leaves to the others: the "Coming soon" badge and blockquote (#4), and the "Nine languages" and board-count claims (#5). The game group here contains only the four policy and help links.
- Line 17, "Lumoxia is an indie studio...", and the About section are not rewritten; the brand "Lumoxia.Art" is used only in the new Links wording ("Follow Lumoxia.Art"), per the requirements.

## Test and acceptance mapping

| Requirement | How the design meets it |
|---|---|
| AC 1, 1a, 1c | Two album bullets, six stores each, same order, Bronze and Hide first |
| AC 1b | No invented link; Tidal flagged for re-verification, drop-only-that-entry rule |
| AC 2 | Game bullet lists Support, Privacy, Terms of Service, Age Suitability |
| AC 3, 4 | Website, GitHub and Patreon kept, descriptive link text, no raw URLs |
| AC 5 | Link-check section and the diff against the requirements tables |
| AC 6, 7 | Instagram and X in the Follow bullet; browser check before merge; hold the change on failure |
| AC 8 | Six bullets in four groups, no table, no badges |
| AC 9 | Solo-studio wording; "Lumoxia.Art" used in the added marketing label |
| AC 10 | Integration notes limit the edit to the Links block |

## Open points carried to tasks

- The owner's answer on the four overrule items above.
- Tidal and social checks at implementation (flagged above).
- Whether `design.md` should be updated if #4 or #5 merge first and shift line numbers (recommended: only the Integration notes line numbers; the markup is unaffected).
