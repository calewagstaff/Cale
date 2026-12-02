# Cale

## Will's Spelling Stadium (`spelling-stadium/index.html`)

A football- and basketball-themed spelling practice app for a fifth grader.

- **Coach's Corner** (for parents): paste the week's words, one per line. Add an optional clue sentence after a colon, e.g. `receive: Will will receive the kickoff.` Saved lists can be switched, edited, or deleted.
- **Warm-Ups**: look, cover, spell, check.
- **Scramble Drill**: put the fumbled letter tiles back in order.
- **Touchdown Drive**: each correct word moves the ball downfield; a miss means retyping the word correctly, and it comes back later in the drive.
- **Buzzer Beater**: a 60-second shootout. 2 points a word, 3 after a streak of three.
- A stat sheet tracks each word's rights and misses, flags "tough words" for extra practice, and marks words mastered.

Words are read aloud so they stay hidden while Will spells. When published as a claude.ai artifact, lists and scores are saved to the artifact. Opened as a plain local file, they're saved in the browser.

## Buckeye Home, Echo Glass (`home-assistant/echo-show-8.yaml`)

A Home Assistant dashboard for the living-room Echo Show 8 (running the Home Assistant kiosk app as "Home Display 1"), in the same Liquid Glass style as the iPhone dashboard. One landscape screen holds the clock, the live front door camera, status pills, quick buttons, Now Playing, all 15 rooms, and the grocery and to-do lists. The colors follow the sun (day, sunrise/sunset, night). Rooms, Media and More pages have their own page buttons, since kiosk mode hides the tab bar.

Needs Mushroom and card-mod from HACS. Paste it into the `show-8` dashboard's Raw configuration editor.
