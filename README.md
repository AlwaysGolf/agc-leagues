# AGC League Standings

Live league standings and the in-venue TV slideshow for Always Golf Club. Served at **leagues.alwaysgolf.com** through GitHub Pages.

- **Phones:** `leagues.alwaysgolf.com`
- **TV slideshow:** `leagues.alwaysgolf.com/?tv`

## How the data flows

The data lives in Google Sheets, so nobody edits this repo week to week.

1. Ryan enters scores in each league's master sheet, the same as always.
2. Each master sheet publishes **only its LEADERBOARD tab** to the web as CSV. Never publish the entire document, because the week tabs show who has paid.
3. The **AGC League Hub** sheet (AGC MAIN → Leagues folder) lists those CSV links (Leagues tab) and the TV promo slides (TV Promos tab).
4. The page reads the hub and the leaderboards every 5 minutes. Rankings, ties, and the "low round of the week" are calculated in the page.

New session: publish the new master sheets' LEADERBOARD tabs and paste the links into the hub. That's it.

## Playoff brackets

Ryan keeps building brackets in Google Slides. He publishes the deck (File → Share → Publish to web) and pastes that link into the league's **Playoff Bracket** cell in the hub's Leagues tab, with **Bracket Slides** listing that league's slides (e.g. `1,2`). While a link is set, the league opens on a Playoffs view on phones, and the TV shows those slides instead of the standings. TV bracket slides reload off-screen every few minutes so score updates appear without flashing. Clear the cells when playoffs end.

## Files

- `index.html`: the built, self-contained page (what's served)
- `promos/`: images for TV promo slides (referenced from the hub's Image column)
- `src/`: source (`index.src.html`), build script, logos, and a snapshot of sheet data used as an offline fallback

The hub, promos, and records CSV links are set in `CONFIG` at the top of `src/index.src.html`. Rebuild with `python3 src/build.py`.

## Playoff division leaderboards (cumulative, no head-to-head)

Used by the 4-Person Scramble. Each division is its own tab in the league master sheet (e.g. `GOLD DIVISION PLAYOFF LEADERBOARD`), published to the web alongside LEADERBOARD (never the week tabs). The published CSV links go in the hub's **Playoff Leaderboards** cell, one per line. The site ranks teams by total to par across the playoff weeks (ties share a spot; Ryan's Playoff Ranking column wins once filled in for every team that has played), shows a Gold/Green/White switcher on phones, and gives each division its own TV slide in place of the regular-season standings. Playoff length = the shortest division's week columns, so a stray extra week column is ignored.

A hub line can carry a name and scoring rule: `White Division (best of weeks 1-2 + week 3) | <csv link>` (2v2 Scramble's 4-team White Division). Only the better of the listed weeks counts; the dropped week is crossed out. A league with both a bracket and a division leaderboard shows the brackets first and the division leaderboard underneath on phones; the TV shows bracket slides first, then the division slide.
