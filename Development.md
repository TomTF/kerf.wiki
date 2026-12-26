Requirements:

- Rust (stable). `rust-toolchain.toml` pulls in `clippy`, `rustfmt` and the target `wasm32-unknown-unknown`.
- `wasm-bindgen-cli` in the version that `crates/kerf-wasm` uses: `cargo install wasm-bindgen-cli --version 0.2.130`
- Node 24
- The Tauri 2 prerequisites for your system (on Windows WebView2 and the MSVC build tools), see [v2.tauri.app/start/prerequisites](https://v2.tauri.app/start/prerequisites/).

Kerf is developed and used on Windows. Other systems are not tested.

All commands run in the repo root, including `vite` and `vitest`: `vite.config.ts` lives there and points to `ui/`. Run from `ui/`, `vite build` fails.

```powershell
npm install
npm run build:wasm       # CAM core (kerf-cam) as WebAssembly to ui/src/lib/wasm/pkg
npm run tauri dev        # app with UI; "Simulator" starts the built-in simulator
npm run dev:ui           # UI only in the browser, with the simulator as the machine (?connect: a stand-in for screenshots, ?view=draw)
npm run sim              # simulator alone on ws://127.0.0.1:8081/
npm run tauri build      # build the release app
```

`dev:ui`, `build:ui`, `check` and `test` build the WebAssembly first on their own. After changes to `kerf-cam`, `kerf-sim` or `kerf-wasm`, run `npm run build:wasm` again before calling `vite` or `vitest` directly.

Checks, better one after another than in parallel:

```powershell
cargo test --workspace
cargo clippy --workspace --all-targets
npm run check                   # svelte-check
npm test                        # vitest, all tests under ui/src
npm run test:e2e                # whole ways through the app, in a browser
npm run test:fluidnc            # Kerf's programs on the real FluidNC firmware
npx vitest run ui/src/lib/job   # only one part
```

`test:fluidnc` needs Linux, or WSL on Windows, with `git`, `make` and `g++` 13. It fetches FluidNC 4.0.3 on the first run and is not part of `cargo test`; see `tools/fluidnc-host/README.md`.

`test:e2e` drives the built web demo with its simulator (Playwright, `e2e/`): draw, plan, set up, cut, pause, stop and resume, reload, G-code, DXF, SVG and STEP files, parts from a stand-in for Onshape, another machine, light and dark. It uses the installed Edge on Windows and Chrome elsewhere.

### Random jobs

Two tests make up jobs, parts inside parts, turned, on odd sheets, and follow each program from start to end. The usual runs are short. For more:

```powershell
$env:KERF_SEEDS = "1000..3000"; cargo test --release -p kerf-cam --test gcode_audit
```

`KERF_SEEDS` also works for `--test fluidnc_firmware -- --ignored`. For the jobs the UI makes on the firmware (turned, resumed, with probes put in), `KERF_RANDOM` sets how many.

GitHub runs all of these on every push and pull request (`.github/workflows/tests.yml`). There, clippy warnings count as errors.

## Layout

| Folder | Contents |
|---|---|
| `crates/kerf-fluidnc` | FluidNC protocol: status reports, messages, WebSocket connection, job streaming, HTTP commands, SD upload, device search |
| `crates/kerf-sim` | FluidNC simulator with SD card and THC simulator; without the feature `server` only the simulated devices, for the browser |
| `crates/kerf-thc` | Connection to the THC: protocol and client |
| `crates/kerf-cam` | CAM core: geometry, templates, text, DXF and SVG import and repair, faces, outlines and flat patterns of 3D models, cut table, kerf compensation, lead-ins, order, arranging, G-code, time estimate |
| `crates/kerf-step` | Reads STEP files into the model of `kerf-cam` |
| `crates/kerf-onshape` | Fetches documents, parts and sketches from Onshape into the same model |
| `crates/kerf-phone` | The page for the phone: serves it in the own network, takes photos and words |
| `crates/kerf-ai` | Requests to the AI providers: address, key, model list, one question with a fixed answer form |
| `crates/kerf-wasm` | `kerf-cam` and the simulator as WebAssembly for the UI (JSON in and out) |
| `tools/fluidnc-host` | builds the FluidNC firmware for the PC, with a simulated table around it, for `npm run test:fluidnc` |
| `src-tauri` | Tauri app: commands between UI and Rust core, machine and THC session, system fonts |
| `ui/src/views` | the views Draw, Cut, Machine, Preview, Library, Settings |
| `ui/src/lib` | UI logic (job, preview, checks, sketch solver, connection, THC) and components; themes in `ui/src/lib/theme` |
| `assets` | app icon |
| `ui/src/lib/profile` | machine profile: format, templates, switching; plasma sources with their cut charts in `sources` |
| `docs` | screenshots and the FluidNC config as a template |

## Themes

All colours are in `ui/src/lib/theme/themes.css`, one block per theme with the same roles, such as `--button`, `--field` or `--warn-fill`. Components use only roles, and a test fails if one has a colour of its own.

To add a theme:

1. a block in `themes.css`,
2. a line in `THEMES` in `themes.ts`,
3. its name under `settings.theme.names` in `index.ts` of each language,
4. for a light one, its colours for the start screen in `index.html`.

Its tile in the settings comes by itself. `themes.test.ts` checks that every role is there and readable.

## Languages

Each language has a folder of its own in `ui/src/lib/i18n` and a line in `languages.ts`.

```powershell
npm run language -- new fr Français   # a new one, as a copy to translate
npm run language -- check fr          # shows what is missing
```

What is missing shows in English.
