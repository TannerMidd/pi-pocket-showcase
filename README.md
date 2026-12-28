# Pi Pocket showcase

An interactive page that shows what Pi Pocket does. The whole page is one agent run, drawn as one glowing line. You can
kill the server, and the run continues.

It has 9 scenes: `hero`, `kill`, `gate`, `swarm`, `crew`, `recall`, `themes`, `more` and `finale`. They are demos in your
browser: no agent runs, and the page asks no other host for anything.

The page is written in [Blood](https://blood-lang.org) with [blood-web](https://github.com/anomalyco/blood-web): markup,
state, simulations, drawing, styles, tests and the site generator.

## What you need

- macOS on Apple silicon (tested on macOS 26.5, M1, 8 GB).
- Blood **0.0.23**: `curl -fsSL https://blood-lang.org/install.sh | sh -s -- --version 0.0.23`
- LLVM and lld for the WebAssembly target: `brew install llvm lld`
- Python 3 for the preview server (macOS developer tools have it).

You do not need to change your shell profile: `./dev` sets its own `PATH`.

## Commands

```sh
./dev build           # islands that changed, then the site in target/dist
./dev build kill      # only this island, then the site
./dev test            # native tests
./dev check           # type check and lint
./dev serve           # http://127.0.0.1:4173 (./dev serve 8080 for another port)
./dev sizes           # size of each asset, plain and compressed
```

Keep the project outside iCloud Drive (see "Build time and memory" in [ENGINE.md](ENGINE.md)).

The first build takes about 40 seconds and 1.2 GB of memory. After that, one changed scene takes about 4 seconds.

## Where things are

| Folder | What it is |
|---|---|
| `engine/kit` | Tokens and themes, CSS output, page bus, clock, icons, buttons, device mock-ups |
| `engine/line` | The line (WebGL2), the circle that changes the theme, and the visitor's place when a phone folds |
| `scenes/<id>` | One scene: state, view, styles, tests |
| `islands/<id>` | Generated entry points that turn a scene into WebAssembly |
| `site` | The generator: HTML, styles and hashed assets |
| `vendor/blood-web` | The unchanged JavaScript runtime of blood-web, with its license |
| `fonts` | Geist and JetBrains Mono, with their licenses |
| `shots` | Screenshots of the finished scenes; the number at the end is the width of the window |

To add or change a scene, read [ENGINE.md](ENGINE.md).

## What is not Blood

- `vendor/blood-web/js/*.js`: the framework's own runtime, copied without changes. This project has no other JavaScript.
- GLSL shaders, as strings in `engine/line/shader.blood`, and CSS, as strings in the `css.blood` files.
- `dev`: a small shell script that calls the compiler.
- `public/icon.svg` and the font files.
