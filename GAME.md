# Cryptadoodle

Status: prototype, build 0.1.0-p3.51. Public at froobaloo.com/cryptadoodle/ (In prototype tag on the hub card). Lifecycle: Prototype, then Now testing, then live.
Part of the Froobaloo game hub (froobaloo.com). Repo: jtoeman/cryptadoodle.

## Concept

A daily cryptogram. Each tile is one letter of a famous quote, shown in code. Each code letter stands for one real letter, and the mapping is shuffled for every puzzle. The mapping never maps a letter to itself.

Players guess the real letter behind a code letter. Every tile with that code letter is revealed when a guess is right. Points depend on how hard a letter is to pin down.

## Rules

- Tap a tile to select its code letter. Type one letter and press Guess or Enter.
- A correct guess reveals every tile with that code letter and scores points.
- A wrong guess costs 1 point.
- A letter already tried for that code letter, or a letter already found, can't be guessed again. It doesn't score or penalize.
- There are no hints.
- A theme line shows the author or subject of the quote. Any puzzle may have one, and it is optional.

## Scoring

- Value of an unrevealed code letter = (number of unrevealed letters left in its word) × (Scrabble tile value of the real letter).
- A letter in several words uses the lowest word value.
- Points are awarded per occurrence. A letter that appears 3 times in the quote scores 3 times its value when guessed.
- Revealing a letter lowers the value of the other letters in its words by one each.
- Tile values: A1 B3 C3 D2 E1 F4 G2 H4 I1 J8 K5 L1 M3 N1 O1 P3 Q10 R1 S1 T1 U1 V4 W4 X8 Y4 Z10.
- Example: a 9-letter word with a Z is worth 9 × 10 = 90 per Z. A 1-letter word with an A is worth 1.
- Daily hidden modifier: each letter gets a random -2, -1, 0, +1 or +2 for the day, added to its tile value before scoring. The final value is never below 1. The modifiers are seeded from the puzzle date, so every player gets the same ones. They are never shown.
- Values are current values. They appear under each unrevealed tile and recalculate after each correct guess.
- Scoring is a playtest starting point. Values are expected to change after playtesting.

## Solve the whole quote

- Solve quote first shows a warning dialog (right, wrong, and a "Don't show this again" option, stored on the device).
- Then a box opens with the whole quote in code, above the answer box, so it stays visible when the phone keyboard is up.
- Solve quote opens a box to type the full quote. Capitals and punctuation don't matter.
- Right: every remaining letter is revealed and the player gets the most points still available, if every remaining letter were guessed right in the best order.
- Wrong: 10 points off. Play continues, and the player can try again.
- The button disappears once the puzzle is solved.

## Solved state

- Shows the score and the max possible score for the puzzle: every guess right, in the best order.
- The quote is shown on completion.

## Letters Used row

- A row inside the entry panel, right above the guess box, labeled "Letters Used". Hidden while empty. (Was a column to the right of the board until p3.50; moved so the board gets the full width.)
- Solved letters: every letter found so far, shown in the same color as solved tiles on the board. Shown whatever is selected.
- Tried letters: when a code letter is selected, the wrong guesses already tried for that code letter, in grey. Wrong guesses for other code letters aren't shown, since they don't affect this guess.
- Nothing is shown when no tile is selected and nothing is solved.

## Layout

- Mobile first: 375 to 430 px. No horizontal scroll.
- Words never wrap. Tiles are as large as fits the longest word, up to 44 px, and resize with the window. The board uses the full column width.
- Header: Froobaloo badge (links to the hub) on the left; How to play, Archive and Stats on the right. Then the title with the theme beside it.
- Order: header, title and theme, board, Solve quote, footer.
- Entry panel (selected letter info, Letters Used, guess box, Guess, score). On phones (under 720 px) it is fixed to the bottom of the screen, above the browser toolbar and the home indicator (safe area), and the page is padded by its height so nothing is hidden under it. It floats above the keyboard while typing and goes away once the quote is solved. On desktop it sits under the board.
- Last guess shows the guessed letter as a tile, then the result: "right, +N" or "wrong, −1".
- Footer: links to every other Froobaloo game (from the hub kit's game list), credits, Froobaloo home, build number, Ko-fi.

## Quotes

- Prototype set: To be or not to be (Shakespeare, Hamlet); Knowledge is power (Francis Bacon); Where there is a will, there is a way (Proverb); Stay hungry, stay foolish (Whole Earth Catalog).
- Source: the shared Google Sheet (froobaloodb), tab "Cryptadoodle", columns Date, Quote, Theme. A quote belongs to its date. There is no status.
- The game reads the tab in the browser (gviz CSV, as Sourceword does) and uses today's row (New York date) as the daily quote.
- Past puzzles: a list of every quote dated today or earlier, newest first. Future dates are never listed or played.
- ?day=YYYY-MM-DD opens that past puzzle directly.
- If the sheet is unreachable or the tab is missing, the built-in prototype quotes are used.
- Open issue: the whole tab is downloaded to the page, so future rows can be read by anyone who looks at the network response. See the open items.

## Analytics

- Amplitude project Cryptadoodle. Sends nothing until the player taps Allow on the first-visit banner.
- Email signup: the solved box shows the hub kit's signup box (tag cryptadoodle). Event "Email Signup Submitted" with game and location results, never the address. The address goes only to Kit through the Froobaloo Worker; the Froobaloo privacy page covers it.
- Events: puzzle_started (date, archive), guess_made (result right/wrong, score, date), puzzle_solved (date, score, max_possible, guesses), share_clicked (date).
- Sent with the Amplitude HTTP API (no third-party script). A random device ID is created only after Allow.
- No quote text, names, or accounts are sent. Changed later in Stats: "Share anonymous play events with the developer".
- No consent (No thanks or never answered) means no events.

## Sharing

- After a solve, Share result sends a short message and, where the phone supports it, the cipher board as a PNG.
- Message: game name and date, "Solved. Score X of Y possible.", and a link to that day's puzzle (?day=YYYY-MM-DD).
- Image: the cipher board only, no quote, theme, mapping or score. Drawn from the live puzzle. Wraps by word, so long quotes add rows.
- Without image sharing, the text alone is sent, or copied to the clipboard.

## Tutorial

- Desktop: the card sits near the middle of the screen, never below the top of the entry area. Phones keep it inside the entry panel.
- Site verification meta tag (alldle-verify) is in the page head.

- Built in 0.1.0-p3.10 and reworked in 0.1.0-p3.19 and p3.20: interactive guide started from How to play.
- Steps: tap a tile, make a guess, see a reveal, keep going. No answers are given.
- Same rules as a real puzzle. Scores and max possible are shown when solved.

## Open items

- Playtest 0.1.0-p3.9 and tune scoring values.
- Small tiles on narrow phones with long words (8+ letters) can still fall below the 44 px tap target, though the full-width board makes this rarer since p3.50.
- Tutorial: confirm step wording after playtest.
- Tutorial and How to play are one entry point (How to play button). The tutorial runs on the current puzzle.
- Spoiler exposure: the whole sheet tab is public, so future quotes can be read from the network response. Fix: serve only today and past rows from an Apps Script endpoint, as Caseboard does for its reports.
- Sourceword CC BY-SA attribution is unverified. Confirm before any public launch.
- Word list license: the Wordsummit list is unlicensed in its repo and is not planned for use.
- Nothing is public until the owner approves a release.

## Build log

- 0.1.0-p3.51: share tracking. Share Tapped replaces Share Clicked; Share Completed (method share_sheet or clipboard) fires when the share sheet closes without a cancel or the copy works.
- 0.1.0-p3.50: Froobaloo hub fit. Froobaloo badge in the header (way back to the hub); Archive and Stats moved up to the header. Letters Used moved from a side column into the entry panel, so the board uses the full width (bigger tiles, fewer rows). On phones the entry panel with the score is pinned to the bottom, clear of Safari's toolbar. Footer lists the other games.

- 0.1.0-p1: first prototype, quotes and scoring rules.
- 0.1.0-p2: single text entry, tap-to-select tiles.
- 0.1.0-p3: alerts, wrong-guess penalty, score above puzzle, letter column, theme line.
- 0.1.0-p3.1 to p3.3: score and alert visibility, Guess button fix, Enter key.
- 0.1.0-p3.4 to p3.5: letter column to the right, feedback as "Last guess", score under entry.
- 0.1.0-p3.6: no repeat guesses, Clear removed, max possible score, Letters Used header.
- 0.1.0-p3.7: divider full height, board centered.
- 0.1.0-p3.8: words never wrap, tiles shrink to fit.
- 0.1.0-p3.9: Letters Used header at theme level, narrow column, no self-mapping.
- 0.1.0-p3.10: interactive tutorial on a short quote.
- 0.1.0-p3.11: reads daily quotes from the shared froobaloodb sheet, with built-in fallback.
- 0.1.0-p3.12: on phones, keeps the selected tile on screen when the keyboard opens.
- 0.1.0-p3.13: on phones, the code line and guess box float directly above the keyboard, inside a blue border.
- 0.1.0-p3.44: favicon (favicon.svg), Apple touch icon, theme color, and social preview tags with a card image.
- 0.1.0-p3.43: desktop tutorial never covers the text entry area. Site verification meta tag added.
- 0.1.0-p3.42: Letters Used shows solved letters in the solved-tile color, plus the wrong guesses tried for the selected code letter only. Other guesses are hidden.
- 0.1.0-p3.41: solve warning is its own dialog with "Don't show this again". The solve box shows the whole quote in code and stays above the phone keyboard.
- 0.1.0-p3.40: Solve quote: type the whole quote. Right reveals everything and awards the most remaining points. Wrong costs 10. Max-points calculation is faster and uses the daily modifiers. Analytics: Solve Quote.
- 0.1.0-p3.36 (Solve quote, renumbered p3.40): type the whole quote. Right reveals everything and awards the most remaining points. Wrong costs 10. Max-points calculation is faster and uses the daily modifiers.
- 0.1.0-p3.35: solved panel (score, quote, Share result) moved above the board and scrolled into view on solve, so it's visible on phones without scrolling.
- 0.1.0-p3.34: tutorial's last step has Next and Done, so it never gets stuck. Phone keyboard handling is throttled to one update per frame, to stop the flicker loop.
- 0.1.0-p3.33: tutorial's first real-turn step reads "Now take your first real turn..." (real in bold).
- 0.1.0-p3.32: tutorial copy box uses the accent color, matching its thick border. Buttons inside it are dark.
- 0.1.0-p3.38: event names use the title-case convention used by the other games: Puzzle Started, Guess Made, Puzzle Completed (was puzzle_solved), Share Clicked.
- 0.1.0-p3.39: analytics now goes to the Froobaloo Amplitude project (key 6ae928be...), the same project as the hub and the other games. Every event carries game: cryptadoodle.
- 0.1.0-p3.37: public (noindex removed). Analytics events carry game: cryptadoodle.
- 0.1.0-p3.36: a solved day marks Cryptadoodle as played on the hub (kit markPlayed). Needs a hub menu card to show the mark.
- 0.1.0-p3.31: daily hidden letter modifiers (-2 to +2, never below 1) seeded from the date. Desktop tutorial sits in the middle of the screen; its card lets clicks through to the tiles.
- 0.1.0-p3.30: share sends a link to that day's puzzle and, where supported, a cipher-only image. Text is the same length for any quote.
- 0.1.0-p3.29: anonymous play analytics to Amplitude, only after the player allows it. Consent banner on first visit, toggle in Stats.
- 0.1.0-p3.28: Orchid color theme (dark background, magenta accent, lavender for found letters, rose for wrong).
- 0.1.0-p3.27: tutorial sits inside the entry panel, so it floats with the entry above the keyboard on phones instead of being covered. Selected tile scrolls above the panel.
- 0.1.0-p3.26: Letters Used shows every guessed letter. Green if it is in the quote, grey if not. Two per row to keep the column short.
- 0.1.0-p3.25: Night Desk visual theme (dark slate, amber accent, teal found, coral wrong; Inter and JetBrains Mono).
- 0.1.0-p3.24: no random quote flashes on load. The page waits for the sheet (a loading line shows meanwhile) and falls back to built-in quotes only if the sheet fails.
- 0.1.0-p3.23: Stats (played, solved, current and best streak, best score) kept on the device. Share result after a solve, with the score and link but no quote.
- 0.1.0-p3.22: first-time visitors get the tutorial automatically. Done or How to play turns it off, and it stays off on return visits (stored on the device).
- 0.1.0-p3.21: connected to the shared sheet (Cryptadoodle tab). Dates without a year (10/20) get the nearest year to today.
- 0.1.0-p3.20: the tutorial works along with today's puzzle (no separate quote, no Back button). How to play toggles it on and off.
- 0.1.0-p3.19: interactive tutorial. Waits for taps and guesses, highlights tiles that share a code, explains scoring in steps, and shows the Letters Used explanation after the first wrong guess. Same-code tiles are highlighted in the real game too.
- 0.1.0-p3.18: tutorial steps advance on their action or on Next, so they can't get stuck.
- 0.1.0-p3.17: How to play is a separate round; today's progress is kept and restored. Tutorial opens with a welcome and the incentive. Letters Used is centered above its column.
- 0.1.0-p3.16: archive of past quotes (Past puzzles, ?day=), no status concept, tiles up to 40 px.
- 0.1.0-p3.49: email signup box in the solved box, under Next up. Logs Email Signup Submitted after consent.
- 0.1.0-p3.48: footer links Froobaloo home; "Past puzzles" renamed "Archive" (shared term).
- 0.1.0-p3.15: hosted as a hidden test build at froobaloo.com/cryptadoodle/ (noindex, no menu card).
- 0.1.0-p3.14: How to play and Tutorial are one thing. How to play runs the interactive tutorial, with a blue border.
