# Building & internals

## Build it yourself

Everything goes through one script, `build.py`, on Windows, macOS and Linux.

### 1. Install the requirements

| | Windows | macOS | Linux |
|---|---|---|---|
| Python 3.9+ | [python.org](https://www.python.org/downloads/) (tick "Add python.exe to PATH") or `winget install Python.Python.3.13` | `brew install python` | `sudo apt install python3` (or your distribution's package) |
| Rust | [rustup-init.exe](https://rustup.rs) | `curl https://sh.rustup.rs -sSf \| sh` | `curl https://sh.rustup.rs -sSf \| sh`, plus a C linker: `sudo apt install build-essential` |

Rust is only needed the first time: `setup` compiles Spider, the WebAssembly-to-Luau translator, from source. Open a new
terminal after installing it so `cargo` is on the PATH. Git is not required.

About 2 GB of disk space is used, mostly by the Emscripten compiler. On Windows, keep the project in a short path such
as `C:\dev\imgui-roblox`: Emscripten's files nest deeply and can hit the 260-character path limit.

### 2. Get the source

Download the repository as a zip from the green **Code** button and extract it, or `git clone` it.

### 3. Set up the toolchains

In the project folder (use `python3` instead of `python` on macOS and Linux):

```bash
python build.py setup
```

This downloads, into `third_party/` and `.tools/`:

| Tool | Version | Used for |
|---|---|---|
| Dear ImGui | v1.93.1 and docking commit `144727fa` | the C++ sources of the master and docking branches |
| dear_bindings metadata | v0.29, for both branches | generating the Luau API |
| ImGuiColorTextEdit | commit `04fb0b5e` | the IDE addon |
| ImPlot | commit `819f2006` | the ImPlot addon |
| ImGuizmo | commit `5b473bc3` | the ImGuizmo addon |
| imnodes | commit `2d0c280b` | the ImNodes addon |
| imgui_markdown | commit `4acbf805` | the Markdown addon |
| ImGuiNotify | commit `d00e45f8` | the Notify addon |
| Emscripten | 7.0.1 | C++ to WebAssembly |
| Spider | commit `938a6d90` | WebAssembly to Luau (compiled with cargo) |
| Luau CLI | 0.748 | running the tests |

Running it again skips whatever is already there. If a download is interrupted, delete the half-extracted folder it
names and run `setup` again.

### 4. Build

```bash
python build.py
```

A few minutes later, `dist/` has the four bundles and the six addons:

| File | Size | |
|---|---|---|
| `imgui.luau` | 2.85 MB | Dear ImGui without the demo window and debug tools |
| `imgui_debug.luau` | 3.99 MB | with the demo window, Metrics/Debugger and debug tools |
| `docking.luau` | 3.28 MB | the docking branch without the demo window and debug tools |
| `docking_debug.luau` | 4.49 MB | the docking branch with the demo window and debug tools |
| `ide.luau` | 1.69 MB | the IDE addon, for any of the four |
| `implot.luau` | 2.60 MB | the ImPlot addon |
| `imguizmo.luau` | 0.51 MB | the ImGuizmo addon |
| `imnodes.luau` | 0.27 MB | the ImNodes addon |
| `markdown.luau` | 0.06 MB | the Markdown addon |
| `notify.luau` | 0.07 MB | the Notify addon |

The first build also makes position-independent copies of Emscripten's libc and libc++ for addons (`setup` does it too).

| Command | |
|---|---|
| `python build.py` | every bundle |
| `python build.py docking ide` | only the named files: `imgui`, `imgui_debug`, `docking`, `docking_debug`, `ide` |
| `python build.py --opt=-Oz` | smallest bundles (see [size options](#size-options)) |
| `python build.py --no-minify` | keep Spider's readable names and layout, for debugging |
| `python build.py --no-optimize-directive` | leave out the `--!optimize 2` line |
| `python build.py clean` | delete `build/` and `dist/` |

### 5. Test

```bash
python build.py test                 # every test on every bundle
python build.py test text_metrics_test  # one test
python build.py test --only docking  # one bundle
python build.py test examples       # only the scripts in examples/
python build.py test share_test     # two scripts sharing a context, on pairs of bundles
python build.py toolchain            # a small C program through Emscripten, Spider and Luau
python build.py bench                # frame time of a demo scene
```

Each test writes `build/test/<test>_<bundle>.out.txt` and an `.html` file that replays the recorded drawing calls in a browser.

### Troubleshooting

| Message | Fix |
|---|---|
| `missing ...: run python build.py setup first` | Run `setup` |
| `Spider is compiled from source and needs Rust` | Install Rust, open a new terminal, run `setup` again |
| `... exists but is incomplete` | Delete the named folder and run `setup` again |
| `no Luau CLI found` | Run `setup`, or pass `--luau path/to/luau` |
| A linker error while compiling Spider on Linux | Install a C toolchain (`build-essential`) |
| Path or file name too long (Windows) | Move the project to a shorter path |

## How it works

```
Dear ImGui C++ --em++--> WebAssembly --Spider--> Luau --optimize_luau, minify_luau--> bundle.py --> <bundle>.luau
```

**Compilation.** `src/imgui_rbx.cpp` (the backend) and flat C wrappers generated by `tools/gen_bindings.py` are compiled
with the unmodified Dear ImGui sources by `em++ -Os -sSTANDALONE_WASM` into a module with no JavaScript glue, from about
0.5 MB (`imgui.luau`) to 0.9 MB (`docking_debug.luau`); an addon's modules take from 0.01 MB (Markdown, Notify) to 0.35 MB (ImPlot) each.
Fonts are never rasterized, so `src/rbx_stbtt_stubs.cpp` stands in for stb_truetype and the linker drops it.

**Addons.** An addon's C++ (for the IDE: ImGuiColorTextEdit and `src/addons/text_editor.cpp`) is compiled at `-Oz` into
a position-independent side module for each Dear ImGui branch, with Emscripten's libc and libc++ linked in, then
translated like a bundle and packed by `tools/bundle_addon.py`. `ImGui.Init({ Addons = ... })` links the module into the
running bundle the way a dynamic linker would: its data goes in memory from the bundle's `memalign`, its functions join
the bundle's function table, it shares the bundle's stack, and its imports resolve to the bundle's exports. Every bundle
exports what the addons import, and `build.py` stops if a bundle misses something. Master and docking have different ABI requirements. The addon packer stores identical translated statements once
and selects the imports and other branch-specific code when linking. Addon exports are plain C functions
(`RBX_EXPORT` in `src/addons/addon_common.h`); their signatures, read from the module, let `luau/addons/common.luau`
pass negative ints and return signed ones. `src/addons/addon_support.cpp` gives every module a clock and calendar
functions from the runtime, and the enums in a library's header become Luau tables at build time.

**libc.** Translating musl's `printf`, `scanf` and math functions would add megabytes of emulated 64-bit arithmetic, so
`src/rbx_libc.cpp` turns them into WebAssembly imports implemented with Luau builtins (`math.*`, `string.format`,
`tonumber`); C varargs are read straight out of linear memory.

**Translation.** [Spider](https://github.com/SovereignSatellite/Spider) turns the module into Luau; linear memory is a
`buffer`. Two passes follow:

| Step | `imgui_debug.luau` in 1.1.0 |
|---|---|
| Spider output | 12.06 MB |
| `tools/optimize_luau.py`: float32 rounding with `vector.create(x, 0, 0).x`, direct float stores, i32 wrapping with `% 4294967296`, simpler signed comparisons | 12.02 MB |
| `tools/minify_luau.py`: shortest free names, no redundant parentheses or whitespace, token stream checked | 4.40 MB |
| `tools/bundle.py`: adds the generated Luau API, renderer and runtime, compacts the code below the header to one line in current releases | 4.64 MB |

The header's `--!optimize 2` makes Luau compile the bundle at optimization level 2 even where `loadstring` defaults to 1.

**Rendering.** Dear ImGui renders with anti-aliasing off, so its draw lists contain plain triangle fans.
`luau/renderer.luau` walks them once for all three modes: triangles sharing a first vertex are regrouped into the shapes
that produced them (rectangles, lines, circles, rounded rectangles, gradients), clipped on the CPU against each clip
rectangle, and sent to DrawingImmediate calls, pooled Drawing objects, or pooled Roblox UI instances in Studio mode.
Drawing and Studio only write properties that changed.

**Text.** The font loader measures each glyph's advance with the font that will draw it (Drawing `TextBounds`, else
`TextService`) and gives each glyph a 1x1 atlas texel encoding its codepoint and font slot. The renderer reads that
texel under each textured quad to rebuild runs of text. Each font and size is also checked a few frames after first use
against the drawn width of a sample sentence, and its advances are rescaled if they disagree by more than 1.5%. Until
then, and always in DrawingImmediate mode, each word is drawn at the position Dear ImGui gave it.

**Input.** `UserInputService` feeds the mouse, wheel, keys and window focus. Keys are translated with
`GetStringForKeyCode`, so shortcuts follow the player's layout. Typed text comes from a hidden `TextBox` that takes focus
while a Dear ImGui text field is active. While the mouse is over a window, a transparent `ScrollingFrame` marks clicks
and wheel input as processed, and while Dear ImGui wants the keyboard a `ContextActionService` sink blocks game key
bindings. These GUI objects go in `gethui()` or `CoreGui` when allowed, otherwise in `PlayerGui`.

## Size options

Core bundles default to `-Os`. Use `--opt=-O2` to favor runtime speed or `--opt=-Oz` for the smallest output.
Addon C++ always uses `-Oz`. The table below records the historical `imgui_debug.luau` measurements from 1.1.0.

| `--opt` | WebAssembly | Bundle | Load |
|---|---|---|---|
| `-O2` (1.1.0 default) | 831 KB | 4.64 MB | 0.83 s |
| `-Os` | 695 KB | 3.84 MB | 0.61 s |
| `-Oz` | 617 KB | 3.34 MB | 0.51 s |
| `-O3` | 880 KB | 4.99 MB | about as `-O2` |

Frame times between these differed by less than the measurement noise (a few percent).

## Performance

`python build.py bench` draws the demo window with most sections open, the Metrics window and the Style Editor, with
the Luau CLI interpreter. Compared with the first version of the project, measured in the same run (1.1.0):

| | Before | Now |
|---|---|---|
| `imgui_debug.luau` | 12.64 MB | 4.63 MB |
| Frame at Luau `-O1` (typical `loadstring`) | 46.1 ms | 39.1 ms (the bundle compiles itself at `-O2`) |
| Frame, both at `-O2` | 40.4 ms | 39.1 ms |

## Tests

The tests in `tests/harness` run the real bundle under the Luau CLI, with mock `DrawingImmediate`, `Drawing`,
`UserInputService` and GUI objects:

| Test | Checks |
|---|---|
| `api_test` | generated API: buttons, checkbox, slider, typing, style fields, out parameters |
| `api_guide_test` | every example on the [Luau API guide](Luau-API-Guide) runs without an error or assertion |
| `render_modes_test` | the same window in both modes: native circles, identical text, pooled Drawing objects, cleanup |
| `text_metrics_test` | a font 20% wider than measured: per-word placement, correction, no overflow, merged lines once verified |
| `init_options_test` | auto-detection, Theme, Scale, IniSettings, fonts, custom renderers, option errors |
| `input_test` | AZERTY layout, wheel blocking, hidden TextBox typing, paste, AltGr, cleanup |
| `shape_detection_test` | only real circles become circles |
| `help_section_test` | long scrolling content draws correctly |
| `measure_test` | glyph metrics from Drawing text objects and their fallbacks |
| `demo_stress_test` | 400 frames clicking through the demo window, no assertion or error |
| `shutdown_test` | `ImGui.Shutdown()` from inside `OnFrame`: the frame ends cleanly, everything is removed, `Init` works again |
| `docking_test` | docking on by default, windows docking into a dockspace as tabs, `Docking = false` |
| `implot_test` | `implot.luau`: enums, colormaps, spec errors, then plots drawing their titles, legend entries and labels, axis limits, pixel conversions, drag tools, `PlotHistogram`, the plot draw list and item colors |
| `imguizmo_test` | `imguizmo.luau`: decompose and recompose, CFrame, view and projection matrices, style, the grid and gizmo drawn, nothing moving without input, dragging the X handle moves the matrix |
| `imnodes_test` | `imnodes.luau`: nodes and attributes drawn, node positions and dimensions, no link events without input, selection, saving and loading the editor state, an editor owned by the script |
| `markdown_test` | `markdown.luau`: headings, emphasis, list items and links drawn, heading sizes and configs, a clicked link returned |
| `notify_test` | `notify.luau`: toasts of each type drawn, a toast button runs its function, removing, clearing, dismissal after `DismissTime` |
| `text_editor_test` | `ide.luau` linked into the bundle: `Addons` checks, then `ImGui.TextEditor`: UTF-8 text, languages, options, palette colors, cursors, find and replace, undo, typing into a focused editor, a 2000-line document, `Destroy`, `Shutdown` and linking again |
| `share_test` | two scripts with their own copy of a bundle: one context and frame loop, a theme and font per script, the first script leaving, moving to a fuller bundle (window positions, styles, fonts and text editors included), bundles that stay separate, an addon linked into a context that lacked it, `Share = false` |

`help_section_test` and `demo_stress_test` run on the `_debug` bundles, `docking_test` on the two docking bundles, and
the rest, the addon tests included, on all four. `share_test` runs on six pairs of bundles (`SHARE_PAIRS` in
`build.py`).

Every script in `examples/` is tested as well. It runs against the bundle its `loadstring` line downloads, with
stand-ins for Roblox services and executor functions (`tests/harness/example_env.luau`), and fails on any error or
warning.

## Project layout

| Path | |
|---|---|
| `build.py` | setup, build, test, benchmark |
| `src/imgui_rbx.cpp` | backend: font loader, input, frame and draw-table exports |
| `src/rbx_libc.cpp`, `src/rbx_host.h` | libm/printf/scanf routed to Luau |
| `src/rbx_stbtt_stubs.cpp` | stands in for stb_truetype |
| `src/imconfig_roblox.h` | Dear ImGui configuration |
| `src/addons/text_editor.cpp` | the IDE addon's exports over ImGuiColorTextEdit |
| `src/addons/implot.cpp`, `imguizmo.cpp`, `imnodes.cpp`, `markdown.cpp`, `notify.cpp` | the other addons' exports |
| `src/addons/addon_common.h`, `addon_support.cpp` | `RBX_EXPORT`, and the clock and calendar functions every addon module gets |
| `luau/runtime.luau` | WebAssembly imports, input, `ImGui.Init`, sharing a context between scripts, addon linking and the public API |
| `luau/addons/ide.luau` | the IDE addon's Luau side: `ImGui.TextEditor` |
| `luau/addons/implot.luau`, `imguizmo.luau`, `imnodes.luau`, `markdown.luau`, `notify.luau` | the other addons' Luau sides |
| `luau/addons/common.luau` | helpers bundled into the addons: calls, strings, arrays and colors in linear memory |
| `tools/bundle_addon.py`, `tools/wasm_info.py` | the addon file, and the imports, exports and sizes read from WebAssembly modules |
| `luau/renderer.luau` | draw data walker, text measurement, DrawingImmediate and Drawing modes |
| `tools/gen_bindings.py` | C wrappers and Luau API from `dcimgui.json` |
| `tools/optimize_luau.py`, `tools/minify_luau.py` | passes over Spider's output |
| `tools/bundle.py` | the single-file bundle and its header |
| `tests/harness/` | headless tests, mocks, benchmark, replay viewer |
| `tests/pipeline/` | the toolchain check's C program |
