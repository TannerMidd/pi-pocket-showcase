# Pi Pocket showcase

**[Open the showcase](https://tannermidd.github.io/pi-pocket-showcase/)**

[![The first scene: "Kill the server. Keep the run." A glowing line runs into a window of Pi Pocket.](public/share.png)](https://tannermidd.github.io/pi-pocket-showcase/)

An interactive page that shows what [Pi Pocket](https://github.com/TannerMidd/pi-pocket) does. The whole page is one agent run, drawn as one glowing line. You can
kill the server, and the run continues.

It has 9 scenes: `hero`, `kill`, `gate`, `swarm`, `crew`, `recall`, `themes`, `more` and `finale`. They are demos in your
browser: no agent runs, and the page asks no other host for anything.

The page is written in [Blood](https://blood-lang.org) with [blood-web](https://github.com/anomalyco/blood-web): markup,
state, simulations, drawing, styles, tests and the site generator.

## How it is built

Blood compiles the line and each of the 9 scenes to its own WebAssembly file. The site generator, also in Blood, draws the
first state of each scene into the HTML. So the page is readable before a scene starts, and without WebAssembly.

For each push to `main`, [GitHub Actions](.github/workflows/pages.yml) installs the pinned compiler, checks and tests the
source, builds all 10 WebAssembly files and the page, and publishes the result to GitHub Pages. The repository has no built
files.

## What you need

- macOS on Apple silicon (tested on macOS 26.5, M1, 8 GB), or Linux on x86-64 (GitHub builds on Ubuntu 24.04).
- Blood **0.0.23**: `curl -fsSL https://blood-lang.org/install.sh | sh -s -- --version 0.0.23`
- LLVM and lld for the WebAssembly target: `brew install llvm lld` on macOS, `apt-get install clang lld` on Ubuntu.
- Python 3 for the preview server.

You do not need to change your shell profile: `./dev` sets its own `PATH`.

## Commands

```sh
./dev build           # islands that changed, then the site in target/dist
./dev build kill      # only this island, then the site
./dev test            # native tests
./dev check           # type check and lint
./dev serve           # http://127.0.0.1:4173/pi-pocket-showcase/ (./dev serve 8080 for another port)
./dev sizes           # size of each asset, plain and compressed
```

The page lives below `/pi-pocket-showcase/`, on GitHub and in the preview. To use another address, change `ORIGIN` and `BASE`
in `site/main.blood`, and `BASE` in `dev`.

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
| `vendor` | The unchanged JavaScript runtime of blood-web with its license, and the license of Blood |
| `fonts` | Geist and JetBrains Mono, with their licenses |
| `public` | The icon and the picture for shared links |
| `reference` | What the real app looks like: measured values and pictures with made-up data |
| `shots` | Screenshots of the finished scenes; the number at the end is the width of the window |

To add or change a scene, read [ENGINE.md](ENGINE.md).

## What is not Blood

- `vendor/blood-web/js/*.js`: the framework's own runtime, copied without changes. This project has no other JavaScript.
- GLSL shaders, as strings in `engine/line/shader.blood`, and CSS, as strings in the `css.blood` files.
- `dev`: a small shell script that calls the compiler.
- `.github/workflows/pages.yml`: the instructions for GitHub.
- `public/icon.svg`, `public/share.png` and the font files.

## Licenses

[MIT](LICENSE), as Pi Pocket. The runtime in `vendor/blood-web` and [Blood](vendor/blood/LICENSE) are MIT too. The fonts
[Geist](fonts/Geist-OFL.txt) and [JetBrains Mono](fonts/OFL.txt) have the SIL Open Font License 1.1. The published site
includes all these texts in `assets/`.
