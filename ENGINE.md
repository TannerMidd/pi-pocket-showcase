# Engine guide for scene agents

Read this first. Then read `scenes/kill`: it is the reference for a finished scene. Before you write Blood, read
`~/.blood/default/share/skill/SKILL.md`.

**Your folder is `scenes/<id>`. Change nothing else.** If the engine lacks something, tell your lead. Do not copy engine
code into your scene.

## The scene contract

The namespace is the scene id. The engine calls these names, so keep them:

```blood
pub struct State { .. }
pub enum Msg { .. }                       // @derive(Copy, Eq, Show)
pub fn new(init: str) -> State            // also runs in the site generator: no effects here
pub fn init(mut s: State, mut cmds: web.Cmds<Msg>)
pub fn on(mut s: State, move msg: Msg, ev: web.Event, mut cmds: web.Cmds<Msg>) -> bool
pub fn host(mut s: State, ev: web.HostEvent, mut cmds: web.Cmds<Msg>) -> bool
pub fn draw(s: State, mut v: web.View<Msg>)
pub fn css() -> str
```

- `on` gets what the visitor does. `host` gets everything else: frames, timers, storage, the bus. Return `true` only when
  the view must be drawn again.
- `draw(new(""))` makes the HTML of the build. It must read well without WebAssembly.
- Put the simulation in its own file without any drawing, as `scenes/kill/run.blood` does. Then you can test it natively.
- The scene ids, in page order: `hero kill gate swarm crew recall themes more finale`. Later scenes load only when they
  come near the window.

## A minimal scene

This compiles as `scenes/gate/scene.blood` with the placeholder's `package.blood` and `css.blood`.

```blood
namespace gate

@derive(Copy, Eq, Show)
pub enum Msg {
    Allow
    Move
    Down
}

@derive(Copy)
pub struct State {
    pub tick: kit.Ticker
    pub waiting: bool
    pub waited: f32
}

pub fn new(_init: str) -> State { State { tick: kit.Ticker.new(), waiting: true, waited: 0.0 } }

pub fn init(mut s: State, mut cmds: web.Cmds<Msg>) {
    s.tick.start(mut cmds, "#gate")
    kit.line_set(mut cmds, .Gate, .Waiting(0.5))
}

pub fn on(mut s: State, move msg: Msg, ev: web.Event, mut cmds: web.Cmds<Msg>) -> bool {
    match msg {
        .Allow => {
            s.waiting = false
            kit.line_set(mut cmds, .Gate, .Working)
            kit.line_pulse(mut cmds, .Gate)
            true
        }
        .Move => {
            kit.pointer_send(mut cmds, ev, false)
            false
        }
        .Down => {
            kit.pointer_send(mut cmds, ev, true)
            false
        }
    }
}

pub fn host(mut s: State, ev: web.HostEvent, mut cmds: web.Cmds<Msg>) -> bool {
    match s.tick.on_host(ev, mut cmds) {
        .Frame(dt) => {
            let ms = s.tick.every(dt, 100.0)
            if ms == 0.0 || !s.waiting { return false }
            s.waited += ms
            true
        }
        _ => false,
    }
}

pub fn draw(s: State, mut v: web.View<Msg>) {
    kit.scene(mut v, .Gate, .Move, .Down) { v =>
        for n in 0u32..3u32 { kit.anchor(mut v, .Gate, n) }
        v.div { v =>
            v.class("wrap")
            kit.title(mut v, .Gate, "Nothing runs until you say so.")
            let secs = (s.waited / 1000.0).to_u32()
            v.p { v =>
                v.class("lead")
                v.text(if s.waiting { "Pi has waited $secs seconds for you." } else { "Allowed. The run continues." })
            }
            if s.waiting {
                kit.button(mut v, .Primary, .Allow) { v =>
                    kit.icon(mut v, .Shield)
                    v.text("Allow")
                }
            }
        }
    }
}
```

## Engine API

All of this is in `engine/kit`. `blood map --sig 'kit.*'` lists the exact signatures (set the variables from `./dev`
first).

### Page parts

| Call | What it does |
|---|---|
| `kit.scene(mut v, .Gate, .Move, .Down) { v => .. }` | The section, with its id, label and pointer events |
| `kit.title(mut v, .Gate, "..")` | The scene's only `h2` |
| `kit.anchor(mut v, .Gate, n)` | A point that the line goes through |
| `kit.button(mut v, .Primary, .Msg) { v => .. }` | A button. One `.Primary` in a scene; the others are `.Quiet` |
| `kit.link_button(mut v, .Quiet, "/x") { v => .. }` | A link with the look of a button |
| `kit.command(mut v, "npx pi-pocket")` | A command with a copy button |
| `kit.demo_note(mut v, "..")` | The quiet line that says "this is a demo" |
| `kit.hidden_text(mut v, "..")` | Text for screen readers only |
| `kit.icon(mut v, .Shield)` | An icon. Always give the control a text or a label too |

### Devices

`kit.phone` and `kit.desktop` draw the frame. Inside: `kit.chat_bar`, `kit.chat`, `kit.person`, `kit.pi_says`,
`kit.step`, `kit.diff`, `kit.working`, `kit.composer`. `scenes/hero/view.blood` uses all of them.

- Set the size with `--u` on `.dev`: `--u: .9px` draws the whole device at 90%.
- On phones set `--field: 16px`, or iOS zooms into the message box.
- While the server is down, the engine makes every device grey.

### The clock

`kit.Ticker` gives simulation time only while the scene is on screen and the tab is visible. Start it in `init`, and give
it every host event first. `tick.every(dt, 50.0)` groups frames; 20 drawings each second are enough for text.
`tick.calm()` is true when the visitor wants less motion.

For something that must also end off screen (a server restart), use `cmds.timeout`, as `kill` does. Use ids below 900.

### The line

| Call | What the visitor sees |
|---|---|
| `kit.line_set(mut cmds, .Gate, .Idle)` | The strands breathe slowly |
| `.. .Working` | Bright packets run down the line |
| `.. .Waiting(0.5)` | Amber, and it stops half way through the scene |
| `.. .Resume(0.4)` | Alive up to 40%, dead after it. Raise the number to let it come back |
| `.. .Fork(5)` | 5 separate branches (2 to 7) in the middle of the scene |
| `.. .Merge` | The branches join again |
| `.. .Dead` | Flat and grey, in this scene only |
| `kit.line_pulse(mut cmds, .Gate)` | One bright pulse: a commit, a message, a report |

The state stays until you change it. Send it only when it changes.

**Anchors** decide where the line goes. The scene's CSS places them:

```css
.ln-gate-0 { left: 50%; top: 0; width: 26px; height: 8px; }
.ln-gate-1 { left: 78%; top: 55%; width: 120px; height: 30px; }
```

`left` and `top` are the point. `width` is the distance between the outer strands. `height` is the strength of the signal
(8 is calm, 44 is the most). Rules:

- The first anchor is at the top of the section and the last one is at `top: 100%`, both near `left: 50%`.
- Anchors must come in order in the HTML. You can put one inside a positioned part (`.stage`, a button) so that it moves
  with that part. `scenes/kill` puts one in the button.
- `display: none` removes an anchor on a screen size.
- The line must not cross small text. Route it beside the text or behind an opaque panel. It can cross a large title.
- Branches of a fork spread over `width`, so use 300 px or more there.

### The bus

`kit.Bus.of(ev)` gives the message of a host event, if it is one: `.Theme`, `.Server`, `.Line`, `.Pulse`, `.Pointer`. The
last theme, server state and line states also reach a scene that loads later.

- `kit.theme_set(mut cmds, theme, x, y)`: the new look grows as a circle from that point of the window and is saved. The
  placeholder in `scenes/themes` shows how to get the point of the tap.
- `kit.server_set(mut cmds, false, .Kill)`: the whole page goes dead, from this scene outward. Whoever calls it must also
  bring the server back.

### The saved run

`kit.RUN_KEY` and `kit.SavedRun` are the only definition of the run that `kill` saves in the browser. `finale` reads the
same one.

### The visitor's place

When the width of the window changes (a folding phone, a rotation, a dragged edge), every scene gets a new height. The
line island then keeps the same part of the same scene in view: `engine/line/keep.blood`. Your scene does nothing for it.

- The page moves in the frame of the change, before the browser paints. A change of only the height never moves it.
- For 0.9 seconds after the change, a scene can still settle to its new height. When the visitor scrolls, the
  engine stops.
- A text field with the focus keeps its place in the window.

### The page list

`finished()` in `site/main.blood` lists the scenes on the page. A scene that is not in the list has no section and no
island, and the line goes past it without a gap.

### Themes and CSS

Write CSS in `css.blood` as one raw string. Use only the color variables: `--desk` (page), `--bg` (screen), `--card`,
`--raised`, `--edge`, `--well`, `--text`, `--bright`, `--muted`, `--accent`, `--ink` (text on accent), `--link`, `--warn`,
`--err`, `--ok`, `--plum`, `--mine`, `--add`, `--del`, `--hold`. Start each class with your scene id: all scenes share
one style sheet.

### Corners

Corners are crisp, as in Pi Pocket. Use only these variables for `border-radius`:

| Variable | Size | Use |
|---|---|---|
| `--r-mark` | 1.5px | State marks, color swatches |
| `--r-tag` | 2px | Inline code, tags, small labels, `e#` sources |
| `--r-seg` | 2px | Parts of a segmented control |
| `--r-row` | 2px | List, tool, ledger and diff rows |
| `--r-control` | 3px | Buttons, fields, chips that you press |
| `--r-card` | 4px | Cards, messages, code blocks |
| `--r-window` | 5px | App windows, large panels |
| `--r-sheet`, `--r-float` | 6px | The message box, sheets, floating panels, launcher, menus |
| `--r-pill` | 999px | Only the real pills of the product |

Inside `.dev` the same names have the scale of the device (`--u`), so write only `var(--r-card)` there too. `50%` is for
real circles: avatars, dots, spinners, drawings. `site/css_tests.blood` fails for every other radius; the few exceptions
are in its list.

## Visual rules

- One idea and one large thing in each scene. The visitor does something, and the line answers.
- Coral (`--accent`) means Pi or the main action. Amber means "waits for you". Green means saved or passed. Red means dead.
- Geist for words, JetBrains Mono for code, paths and numbers from the machine.
- No card grids, gradient text, invented numbers, testimonials or emoji.
- Short, plain sentences. Each claim must agree with `pi-pocket/docs/features.md`. Say quietly that it is a demo, and say
  that new installs start with extensions off when the feature is one.
- Works at 340, 344, 390, 750, 820 and 1440 px, with touch, mouse and keyboard. Touch targets are at least 44 px
  high (36 px inside a device). No scrolling to the side.
- Check Pocket and Catppuccin Latte: Latte is the light one.
- With reduced motion, the engine stops the line and CSS animation. Your simulation can still run; stop your own motion
  with `tick.calm()`.
- Changing text that a screen reader must hear goes in an element with `role="status"`. Do not put streaming text there.

## Traps in Blood 0.0.23 and blood-web

- **No imports.** Write `kit.title`, `web.View`, `std.f32.max`.
- **`$` starts a value in a string.** Write `$$50` for `$50`.
- **A generic view helper needs a bound**: `fn part<M: std.Storable>(mut v: web.View<M>)`. In your scene use
  `web.View<Msg>` and you do not need it.
- **A closure cannot give away a message that it captured.** If a helper takes `move msg: M`, use `v.open("button")` and
  `v.close()`, as `kit.button` does. A `Copy` message in your own scene is fine in a closure.
- **"borrowed view" errors in `draw`**: a method that returns text from a local needs its value where it is used. Bind it
  with `let` first, or call `v.attr(..)` in the closure of the element.
- **No `/* */` comments** in Blood. CSS inside a string can have them.
- `Vec` has no `first`, `last` or `iter`. Use `for x in v` and `v[i]`. `remove` and `insert` can fail: end them with
  `?? return`.
- **Integer and float types never mix.** Use `.to_f32()`, `.to_u32()`. `u32` below zero stops the island.
- **A trap stops the island** and nothing on the page says so. Look in the browser console for `WASM trap`.
- **Give list items a key** (`v.key("r$n")`). Without one, CSS animations play on the wrong row.
- **Slots**: draw parts with `v.key` when `match` swaps one element for another, or the old one is reused.
- `cmds.storage_get` answers `""` for "nothing saved" and for "storage is blocked". Write a probe to tell them apart.
- Run `./dev test` without a name. It caches, so it takes 1 or 2 seconds.
- blood-web #6: the copy button says "Copied" on plain HTTP even when the browser refuses. Fine on HTTPS and 127.0.0.1.
- blood-web #12: a `<select>` in the built HTML loses its value. Use buttons.

## Build time and memory

Measured on an M1 with 8 GB and Blood 0.0.23:

| What | Time | Most memory |
|---|---|---|
| First build, empty cache | 40 s | 1.2 GB |
| One changed scene and the site | 4 s | 0.45 GB |
| All 10 islands after an engine change | 20 s | 0.45 GB |
| Tests | 1 to 8 s | not measured |

Do not keep the project or its Git folder in a place that iCloud Drive can empty, such as `Documents` with "Optimize Mac
Storage" on. When the disk is almost full, macOS moves small files out, and Git stops with "Resource deadlock avoided".

Each agent works in its own git worktree or clone; they share the compiler cache. In one folder `./dev` runs one build at
a time. 3 builds in 3 clones at the same time worked, with about 0.45 GB each; swap use was the same before and after. A browser for each agent
needs more memory than the compiler, so do not run more than 3 scene agents on this machine.

Use your own preview port: `./dev serve 4174`. Stop the server when you finish.

## Before you say it is done

1. `./dev check` and `./dev test` pass.
2. Look at your scene in a real browser at 344, 390, 750 and 1440 px, and read the console. Change between
   344 and 750 px in the middle of your scene: that is a folding phone.
3. Press everything, also at the wrong moment. Kill the server in scene 2 and come back to your scene.
4. Look at your screenshots as a critic, and improve the design at least 2 times.
