# What the real app looks like

The devices of this site are drawings of **Pi Pocket 0.37.3**, the installed release. These values come from a running copy of
it (`test/ref-serve.ts` data, its own `PI_POCKET_DIR`), in Chromium at 2 device pixels per CSS pixel. A color is the pixel of
the capture, not a token. Measured at 390 x 844; at 1440 x 900 the colors are the same.

When the app changes, measure again, change the table, and run `./dev test`: `engine/kit/reference_tests.blood` compares it
with `Theme.surface` and `Theme.palette`.

## Colors

| Name | pocket | lantern | gruvbox | hackerman | latte | What |
|---|---|---|---|---|---|---|
| `mine` | #212329 | #211e1b | #3f4643 | #1e332e | #bdd1f7 | a person's message |
| `mine_edge` | #34363c | #211e1b | #3f4643 | #1e332e | #bdd1f7 | its border |
| `face` | #523633 | #44392a | #45504c | #223f34 | #b6cbf7 | the avatar in the message of the first person |
| `queue` | #1d1f24 | #292522 | #302f2e | #141620 | #e9ebf0 | a waiting message |
| `queue_edge` | #2a2c32 | #3b3732 | #3b3835 | #22252f | #dde0e6 | its border |
| `box` | #23252a | #292522 | #353431 | #1a1d27 | #dce0e8 | the message box at rest |
| `box_edge` | #33353b | #393631 | #4e4a41 | #394049 | #cdd1db | its border |
| `row` | #1f2125 | #292522 | #32312f | #161922 | #e4e7ee | the row of controls |
| `row_line` | #2a2c30 | #292522 | #3b3935 | #21262f | #d8dce4 | the line over the row; also the Plan chip |
| `send` | #2d3034 | #302c29 | #3f3c37 | #252a33 | #d8dae3 | the send button with no text |
| `box_on` | #2a2d32 | #292522 | #3c3935 | #21252f | #dce0e8 | the message box with the focus |
| `box_edge_on` | #a65848 | #48443e | #65847b | #2c864d | #587ff4 | its border |
| `row_on` | #24272c | #292522 | #373532 | #1c1f28 | #e4e7ee | the row of controls |
| `row_line_on` | #2e3137 | #292522 | #3f3c38 | #272c34 | #d8dce4 | the line over the row |
| `send_on` | #32353a | #302c29 | #433f3a | #2a2f38 | #d8dae3 | the send button with no text |
| `chip` | #2c2e34 | #292522 | #3d3a36 | #222730 | #dee0e7 | the model |
| `mode` | #2c2e34 | #36312d | #3d3a36 | #222730 | #dee0e7 | the way to send while Pi works, at 390 px |
| `here` | #432c2a | #393125 | #2d3735 | #11291f | #adc5f0 | the chosen place in the bottom navigation |
| `stop` | #3b2934 | #42322f | #4e3a38 | #133226 | #e0c9d3 | the stop button |
| `fill` | #ff7455 | #d0a463 | #85b7ab | #4bc76c | #57a2ff | the send button with text |
| `bg` | #14161b | #211e1b | #282828 | #0b0c16 | #eff1f5 | the conversation, and the bar over it |
| `well` | #090b0e | #292522 | #1a1a1a | #05060c | #e7e9ed | the calls in an activity (Lantern: its card) |
| `time` | #bfc4cc | #afa79b | #c2ae8c | #c6dde6 | #53566f | the time in a message |
| `face_ink` | #ffc6b9 | #d0a463 | #b5bfa3 | #a2e9c1 | #465078 | the letters in the avatar of the first person |
| `faint` | #888c94 | #9f978c | #9c8d74 | #96a8b1 | #676a81 | quiet words: the time of a run, "Esc ×2 stops", a side message’s time |
| `place` | #9fa3ab | #afa79b | #ae9d7e | #b3c8cf | #51546d | a place in the navigation that is not chosen |
| `rail` | #111318 | #211e1b | #0d0d0d | #020205 | #d6d8db | the places at the left of a wide window |
| `list` | #14161b | #1b1816 | #171717 | #04050b | #e1e3e7 | the list of sessions |
| `find` | #202228 | #292522 | #2e2d2b | #151721 | #e6e7eb | its search field |
| `tabs` | #060709 | #292522 | #111111 | #030307 | #e3e5eb | its tabs |
| `note` | #382524 | #393025 | #363e3d | #112921 | #cbd6f6 | your message in the side chat |

The app's names for our themes: `pocket-neutral` (its default), `lantern`, `gruvbox`, `hackerman`, `catppuccin-latte`.

## Shapes, in CSS pixels

| Part | 390 px | 1440 px |
|---|---|---|
| Message corners (top left, top right, bottom right, bottom left) | 4 4 2 4 | 4 4 2 4 |
| Message padding, with a border of 1 | 11 14 13 | 11 17 13 |
| Message text | 15.6 / 24.3 | 15 / 24 |
| Message head: avatar, name, time | 22, 13.5 / 650, 12 | 20, 11.5 / 650, 11 |
| Message box corners | 6 | 6 |
| Message box: field and row | 42.5 + 50 | 39.5 + 45 |
| Focus ring of the box | 3, accent 16% | 3, accent 16% |
| Send button, stop button | 38, 36 | 30, 30 |
| Waiting message: height, corners | 34, 3 | 34, 3 |
| Activity: head, corners | 44, 4 | 34, 4 |
| Bar over the conversation | 40 | 40 |
| Bottom navigation: height, corners | 58, 5 | none |

Lantern has no card for a message: a line of 2 px at the left, and text over the whole width. Its box has no ring.
In the other themes than Pocket a message has no border.

## Older than 0.37.3

The first version of these drawings had the look of 0.37.0-beta.2. What the release changed:

- The bar over the conversation is 40 px and has no fill; it was 60 px. Its controls have no tiles. The changes button is
  only the counts. The branch and the word "Menu" are gone.
- A message is a neutral card with a border. It was filled with a mix of the accent.
- The marks of the calls have corners of 2 px. They were round.
- A row in the list of sessions is one line of 36 px without the folder. It was 2 lines.

## Pictures

The real app is left, ours is right. The data in them is made up.

- `hero-390.png`, `hero-1440.png`: a run and its end.
- `crew-390.png`: the ways to send with a waiting message, and take turns. `crew-1440.png`: the same with the people panel.
- `side-chat-and-gate-390.png`: the side chat, and the question of the guard.
