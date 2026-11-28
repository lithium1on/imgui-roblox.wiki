# Initializing Dear ImGui: `ImGui.Init`

`ImGui.Init(options)` creates the Dear ImGui context, picks how it is drawn (the **render mode**), hooks up input
and starts the frame loop. Everything else (`ImGui.Begin`, `ImGui.Button`, ...) is available once it returns.

```lua
local ImGui = loadstring(game:HttpGet("https://github.com/lithium1on/imgui-roblox/releases/latest/download/imgui.luau"))()

ImGui.Init({
	RenderMode = "Drawing", -- "DrawingImmediate", "Drawing", "Studio" or "Auto"
	Font = "Monospace",
	FontSize = 14,
})
```

- Returns the `ImGui` table (the same one the bundle returned), so calls can be chained.
- Calling it again while initialized does nothing. Call `ImGui.Shutdown()` first to start over with other options.
- Invalid options raise an error that starts with `[ImGui]`, and nothing is left half-created.

## Getting the bundle

Load the latest release straight from GitHub:

```lua
local ImGui = loadstring(game:HttpGet("https://github.com/lithium1on/imgui-roblox/releases/latest/download/imgui.luau"))()
```

There are four builds: `imgui.luau` (2.85 MB), `imgui_debug.luau` (3.99 MB, with the demo window and
debug tools), `docking.luau` (3.28 MB, Dear ImGui's docking branch) and `docking_debug.luau` (4.49 MB).
Change the file name at the end of the URL to pick one; [addons](#addons) such as `ide.luau` load next to any of them. Loading takes about a second: Luau compiles the whole file. The `--!optimize 2` line in the
bundle's header makes Luau compile it at optimization level 2 even where `loadstring` defaults to 1, which makes
frames about 15% faster.

## Minimal setups

**Potassium (DrawingImmediate)**

```lua
local ImGui = loadstring(game:HttpGet("https://github.com/lithium1on/imgui-roblox/releases/latest/download/imgui.luau"))()
ImGui.Init({ RenderMode = "DrawingImmediate", Font = Drawing.Fonts.Monospace, FontSize = 14 })

ImGui.OnFrame(function()
	if ImGui.Begin("Hello") then
		ImGui.Text("Hello from Potassium")
	end
	ImGui.End()
end)
```

**Other executors (Drawing library)**

```lua
local ImGui = loadstring(game:HttpGet("https://github.com/lithium1on/imgui-roblox/releases/latest/download/imgui.luau"))()
ImGui.Init({ RenderMode = "Drawing", Font = "Monospace", FontSize = 14 })
```

Complete script: [`examples/potassium_demo.luau`](../blob/main/examples/potassium_demo.luau).

## Render modes

| | `"DrawingImmediate"` | `"Drawing"` |
|---|---|---|
| Needs | Potassium's `DrawingImmediate` | an executor with `Drawing.new` |
| Draws with | `FilledRectangle`, `FilledQuad`, `FilledTriangle`, `FilledCircle` and `Text`, issued again every frame | `Square`, `Quad`, `Triangle`, `Circle` and `Text` objects, created once and reused |
| Frames run on | `DrawingImmediate.GetPaint(ZIndex)` | `RunService.RenderStepped` |
| Fonts | `Drawing.Fonts`: `UI`, `System`, `Plex`, `Monospace` | same |
| Circles and rounded corners | native (`FilledCircle`, rounded `FilledRectangle`) | `Circle` objects; rounded corners become polygons |
| Color gradients (color pickers) | small solid cells | same |
| Text partly outside a scrolling region | glyphs less than half inside are hidden | same |
| Words on a line | one `Text` call per word, at the position Dear ImGui gave it | one object per line once the font's advances are verified, one per word before |
| Layering | `ZIndex` is the paint layer | objects use `ZIndex` + draw order |

The two libraries are different APIs. DrawingImmediate is immediate-mode: every shape is a function call made inside a
paint event, again on every frame. Drawing is retained: objects are created once with `Drawing.new` and keep their
properties until they are changed. Drawing mode only writes properties that changed since the last frame, so a UI that
isn't moving costs almost nothing beyond Dear ImGui itself.

With `RenderMode` omitted (or `"Auto"`), the first mode available is used: `"DrawingImmediate"` if
`DrawingImmediate.GetPaint` exists, then `"Drawing"` if `Drawing.new` exists, then `"Studio"` if Roblox UI instances
are available. Read the selected mode from `ImGui.RenderMode` after `Init`.

Both modes draw the same Dear ImGui output: geometry is clipped on the CPU and grouped back into rectangles, lines,
circles, rounded rectangles and triangles.

### Studio

Use `RenderMode = "Studio"` from a `LocalScript`. The backend pools Roblox UI objects in a `ScreenGui` and updates
only properties that change. Use `ImGui.Studio.Parent` to choose the parent, and `ImGui.Studio.ScreenGui` to read the
active GUI. `Name` and `DisplayOrder` in the `Init` options set the GUI name and stacking order.

## Options

All options are optional.

### Rendering

| Option | Type | Default | Description |
|---|---|---|---|
| `RenderMode` | string | `"Auto"` | `"DrawingImmediate"`, `"Drawing"`, `"Studio"` or `"Auto"` (case-insensitive) |
| `ZIndex` | number | `1` | DrawingImmediate: `GetPaint` layer. Drawing: base `ZIndex` of the objects |
| `Alpha` | number `0`–`1` | `1` | Multiplies the opacity of everything drawn |
| `AutoRender` | boolean | `true` | `false` runs no frame loop: call `ImGui.Step()` yourself (see [Driving frames yourself](#driving-frames-yourself)) |
| `DrawingImmediate` | table | global `DrawingImmediate` | The library used by DrawingImmediate mode |
| `Drawing` | table | global `Drawing` | The library used by Drawing mode. DrawingImmediate mode also uses it to measure text |
| `Renderer` | table | none | A custom renderer (see [Custom renderers](#custom-renderers)). A table with `FilledRectangle` is treated as a DrawingImmediate library |

### Text

| Option | Type | Default | Description |
|---|---|---|---|
| `Font` | string or number | `"Monospace"` | The font used for all text. See [Fonts](#fonts) |
| `FontSize` | number | `13` | Font size in pixels |
| `MeasureText` | `function(font, size, text) -> width` | Drawing `TextBounds`, else `TextService` | Measures text, once per character and size. Its widths are trusted: they are not checked against drawn text, and words are merged into lines in both modes |

### Input

| Option | Type | Default | Description |
|---|---|---|---|
| `Input` | boolean | `true` | Feed mouse, wheel, keyboard, typed text and window focus to Dear ImGui |
| `BlockGameInput` | boolean | `true` | While the mouse is over a Dear ImGui window, clicks and the mouse wheel don't reach the game: the camera doesn't zoom or rotate, and a first-person mouse is freed. While Dear ImGui wants the keyboard, game key bindings are blocked |

Typed text follows the player's keyboard layout. While a Dear ImGui text field is active, a hidden `TextBox` has
focus and receives exactly what the keyboard types, including AZERTY and other layouts, AltGr characters and accents.
If the player clicks into another `TextBox`, such as chat, that one keeps focus. Shortcut letters follow the layout
too, so Ctrl+A selects all on the key labelled A. Ctrl+V pastes from the system clipboard.

The hidden `TextBox` and the wheel blocker live in a ScreenGui named `DearImGuiInputSink`, placed in `gethui()` when
the executor has it, else in `CoreGui`, else in `PlayerGui`. If no container accepts it, `Init` warns. Typed letters
then still follow the layout, but other characters use the US layout, and the wheel may zoom the camera.

With `Input = false`, feed events yourself: `ImGui.AddMousePosEvent`, `AddMouseButtonEvent`, `AddMouseWheelEvent`,
`AddKeyEvent`, `AddInputCharacter`, `AddInputCharactersUTF8`, `AddFocusEvent`.

### Display and style

| Option | Type | Default | Description |
|---|---|---|---|
| `DisplaySize` | Vector2 | `Camera.ViewportSize` | Size of the area Dear ImGui lays windows out in |
| `Theme` | `"Dark"`, `"Light"` or `"Classic"` | Dear ImGui's default (dark) | Calls `ImGui.StyleColorsDark/Light/Classic()` |
| `Scale` | number | `1` | Scales every style size and the font (`style:ScaleAllSizes`, `style.FontScaleMain`) |
| `IniSettings` | string | none | Window positions and sizes saved earlier with `ImGui.SaveIniSettings()` |
| `Docking` | boolean | `true` in docking builds | `false` turns docking off in `docking.luau` / `docking_debug.luau`. `true` in the other builds raises an error |
| `SetClipboard` | `function(text)` | `setclipboard` / `toclipboard` when present | Receives text copied inside Dear ImGui |

```lua
-- Remember window positions between executions
ImGui.Init({ RenderMode = "Drawing", IniSettings = if isfile("imgui.ini") then readfile("imgui.ini") else nil })
task.spawn(function()
	while ImGui.IsInitialized() do
		task.wait(5)
		writefile("imgui.ini", ImGui.SaveIniSettings())
	end
end)
```

### Scripts

| Option | Type | Default | Description |
|---|---|---|---|
| `Share` | boolean | `true` | Draw with the Dear ImGui context of other scripts (see [Several scripts at once](#several-scripts-at-once)). `false` gives this script a context of its own |
| `Addons` | addon or list of addons | none | Addon files to link in, such as what `ide.luau` or `implot.luau` returns (see [Addons](#addons)) |

## Fonts

| `Font` value | Drawing font |
|---|---|
| `"UI"` / `0` | `Drawing.Fonts.UI` |
| `"System"` / `1` | `Drawing.Fonts.System` |
| `"Plex"` / `2` | `Drawing.Fonts.Plex` |
| `"Monospace"` / `3` | `Drawing.Fonts.Monospace` |

Glyph advances are measured with the same font that draws the text, so Dear ImGui's layout (word wrapping, item
widths) lines up with it. Monospace fonts line up exactly. Proportional fonts can drift by a pixel or two on long
lines, because kerning is not measured.

Measuring can go wrong inside an executor: some Drawing implementations only update `TextBounds` once the text has
been drawn, so measuring on the spot returns nothing and an estimate is used instead. Two things keep text inside its
window anyway:

- Every font and size is checked a few frames after its first use. A sample sentence is drawn (transparent and
  off-screen) and its `TextBounds` compared with the width the advances give it. If they differ by more than 1.5%, the
  advances are scaled to match and Dear ImGui measures its glyphs again, so wrapping follows the real font.
- Until a font and size is verified, and always in DrawingImmediate mode, each word is drawn at the position Dear
  ImGui gave it rather than as part of a longer string, so a wider font cannot push text past the wrap width or over
  the next item.

`ImGui.GetTextMetricsInfo()` shows what happened:

```lua
local info = ImGui.GetTextMetricsInfo()
print(info.Source) -- "Drawing", "TextService", "MeasureText" or "Estimate"
for _, font in info.Fonts do
	print(font.Font, font.Size, font.Scale, font.Verified, font.Ratio)
end
```

If text still does not fit, the executor's `TextBounds` does not describe the text it draws. Pass `MeasureText` with
widths that do, for example `function(_, size, text) return utf8.len(text) * size * 0.6 end` for a monospace font
whose characters are 0.6 em wide.

More fonts after `Init` (up to 8 in total):

```lua
local big = ImGui.AddFont("UI", 20)
ImGui.OnFrame(function()
	ImGui.PushFont(big, 20)
	ImGui.Text("Large text")
	ImGui.PopFont()
end)
```

## After `Init`

| | |
|---|---|
| `ImGui.RenderMode` | The mode in use: `"DrawingImmediate"`, `"Drawing"` or `"Custom"` |
| `ImGui.HasDocking` | `true` in the docking builds |
| `ImGui.Build` | The bundle's name, e.g. `"imgui"` or `"docking_debug"` |
| `ImGui.GetShareInfo()` | Whether and how the script shares its context (see [Several scripts at once](#several-scripts-at-once)) |
| `ImGui.InitTime` | Seconds `Init` took (typically 5 ms) |
| `ImGui.OnFrame(fn)` | Runs `fn(ImGui)` every frame between `NewFrame` and `Render`. Returns `{ Disconnect() }`. Errors are reported with `warn` and the frame continues |
| `ImGui.Step(dt?, width?, height?)` | Runs one frame. `dt` defaults to the time since the last step |
| `ImGui.GetFrameStats()` | Seconds spent in `Input`, `NewFrame`, `Callbacks`, `Render`, `Draw` and `Total` during the last frame |
| `ImGui.GetTextMetricsInfo()` | How glyph advances were measured and corrected (see [Fonts](#fonts)) |
| `ImGui.IsInitialized()` | `true` between `Init` and `Shutdown` |
| `ImGui.Shutdown()` | Removes the script's callbacks, fonts and text editors. Once no other script shares the context, also disconnects the frame loop and input, removes every Drawing object, and frees the context. Inside an `OnFrame` callback it waits for the frame to end |

```lua
ImGui.Shutdown()
ImGui.Init({ RenderMode = "Drawing", Theme = "Light" }) -- start over with other options
```

## Addons

Addons add C++ widgets to Dear ImGui without growing the bundles: each is its own file, loaded like a bundle and
passed to `Init`.

```lua
local IDE = loadstring(game:HttpGet("https://github.com/lithium1on/imgui-roblox/releases/latest/download/ide.luau"))()
local ImGui = loadstring(game:HttpGet("https://github.com/lithium1on/imgui-roblox/releases/latest/download/imgui.luau"))()
ImGui.Init({ Addons = IDE }) -- or Addons = { IDE, ImPlotAddon }
local editor = ImGui.TextEditor.new()
```

| Addon | Adds |
|---|---|
| `ide.luau` (2.6 MB) | `ImGui.TextEditor`, a code editor (see [IDE addon](IDE-Addon)) |
| `implot.luau` (4.4 MB) | `ImGui.ImPlot`, interactive plots (see [ImPlot addon](ImPlot-Addon)) |
| `imguizmo.luau` (0.5 MB) | `ImGui.ImGuizmo`, move, rotate and scale handles (see [ImGuizmo addon](ImGuizmo-Addon)) |
| `imnodes.luau` (0.4 MB) | `ImGui.ImNodes`, a node editor (see [ImNodes addon](ImNodes-Addon)) |
| `markdown.luau` (0.1 MB) | `ImGui.Markdown`, Markdown text (see [Markdown addon](Markdown-Addon)) |
| `notify.luau` (0.1 MB) | `ImGui.InsertNotification`, toast notifications (see [Notify addon](Notify-Addon)) |

An addon file holds its compiled C++ once for each Dear ImGui branch. `Init` links the right one into the running
bundle, which shares its memory with it, so addons work with all four bundles. Use addons from the same release as the
bundle: `Init` refuses others. Objects an addon creates, such as editors, belong to the script that made them and are
freed by its `ImGui.Shutdown()`.

## Several scripts at once

Every script loads its own copy of a bundle. By default those copies find each other (through `getgenv()`, or `shared`
where it is missing) and draw with **one Dear ImGui context**: the first script's bundle runs the frame loop and input,
and the other scripts add their `OnFrame` callbacks to it. Windows from different scripts then stack, take focus and
dock like the windows of a single script, instead of being drawn on top of each other.

- **Each script keeps its style and font.** `Theme`, `Scale`, `Font` and `FontSize` apply to that script's windows,
  and `ImGui.GetStyle()` and `ImGui.StyleColorsDark()` change only the calling script's style.
- **The rest is shared.** `RenderMode`, `ZIndex`, `Alpha`, `Input`, `BlockGameInput`, `DisplaySize`, `Docking`,
  `MeasureText` and `SetClipboard` come from the first script. `ImGui.GetIO()` is the shared context's.
- **Scripts come and go.** `ImGui.Shutdown()` removes one script; the others carry on, even when the first script leaves.
- **The fullest bundle wins.** When a script loads a bundle with more than the one in use (docking or the demo window),
  every script moves to that bundle: window positions, dock layouts, styles, added fonts and addon objects such as text
  editors come along. When two bundles each have something the other lacks, such as `docking.luau` and
  `imgui_debug.luau`, their scripts stay separate and a warning says so.
- **Addons follow the script.** A script's `Addons` are linked into the context it joins, even when the scripts already
  there loaded none. Only the scripts that list an addon get what it adds to `ImGui`.
- **Opting out.** Scripts with `Share = false`, `AutoRender = false` or a custom `Renderer` get a context of their own.

`ImGui.GetShareInfo()` returns `nil` before `Init`, then:

| Field | |
|---|---|
| `Shared` | `true` when the script draws with a context other scripts can join |
| `Role` | `"host"` when this script's bundle runs the context, `"client"` when another script's bundle does, `"private"` without sharing |
| `Scripts` | How many scripts draw with the context |
| `Build` | The bundle running the context, e.g. `"docking_debug"` |

```lua
local ImGui = loadstring(game:HttpGet("https://github.com/lithium1on/imgui-roblox/releases/latest/download/imgui.luau"))()
ImGui.Init({ Theme = "Light" })
local info = ImGui.GetShareInfo()
print(info.Role, info.Scripts, info.Build) -- e.g. client 2 docking
```

## Driving frames yourself

With `AutoRender = false`, nothing runs until you call `ImGui.Step()`. DrawingImmediate functions only work inside a
`GetPaint` event, so in that mode, step from your own connection:

```lua
ImGui.Init({ RenderMode = "DrawingImmediate", AutoRender = false })
DrawingImmediate.GetPaint(5):Connect(function()
	ImGui.Step()
end)
```

```lua
ImGui.Init({ RenderMode = "Drawing", AutoRender = false })
game:GetService("RunService"):BindToRenderStep("ImGui", Enum.RenderPriority.Last.Value, function(dt)
	ImGui.Step(dt)
end)
```

## Custom renderers

`Renderer` can be any table with these functions. Coordinates are screen pixels, `rgb` is `0xBBGGRR` and `alpha` is
`0`–`1`.

| Function | Required | Called for |
|---|---|---|
| `Rect(x0, y0, x1, y1, rgb, alpha)` | yes | Axis-aligned rectangles, already clipped |
| `Polygon(xs, ys, n, rgb, alpha)` | yes | Convex polygons (triangles, lines, arrows), already clipped |
| `Text(x, y, fontSlot, size, rgb, alpha, text, width, clipX0, clipY0, clipX1, clipY1)` | yes | One run of text. `fontSlot` is 0 for `Init`'s font and increases with `AddFont` |
| `Circle(cx, cy, radius, rgb, alpha, clip...)` | no | Filled circles. Return `true` if drawn, else they arrive as polygons |
| `RoundedRect(x0, y0, x1, y1, rTL, rTR, rBR, rBL, rgb, alpha, clip...)` | no | Rounded rectangles. Return `true` if drawn |
| `GradientRect(x0, y0, x1, y1, colTL, colTR, colBR, colBL, alphaScale)` | no | Gradients (colors are `0xAABBGGRR`). Return `true` if drawn, else they arrive as solid cells |
| `BeginFrame()` / `EndFrame()` | no | Around each frame |
| `GetDisplaySize()` | no | Returns `width, height`, used when `DisplaySize` is not set |
| `Destroy()` | no | Called by `ImGui.Shutdown()` |
| `ClipsText` / `ClipsShapes` | no | `true` when `Text` / `Circle` / `RoundedRect` clip themselves to the clip rectangle. Such calls also arrive when the shape is partly outside it |
| `AnchorWords` | no | `true` to receive one `Text` call per word even once the advances are verified (DrawingImmediate mode sets it). Ignored when `MeasureText` is given |

Unless `ClipsShapes` is set, `Circle` and `RoundedRect` only receive shapes that lie fully inside the clip rectangle.

## Errors

| Message | Cause |
|---|---|
| `unknown RenderMode ...` | A `RenderMode` other than `"DrawingImmediate"`, `"Drawing"` or `"Auto"` |
| `no render mode is available here` | `"Auto"` found neither `DrawingImmediate` nor `Drawing` |
| `RenderMode "DrawingImmediate" needs the DrawingImmediate library` | Not running in Potassium: use `"Drawing"` |
| `RenderMode "Drawing" needs the Drawing library` | The executor has no `Drawing.new` |
| `DrawingImmediate.GetPaint is missing` | A DrawingImmediate library without `GetPaint`: set `AutoRender = false` and call `ImGui.Step()` yourself |
| `unknown font ...` / `... fonts are Drawing font indices ...` | A font name other than the four above, or a value that is neither a name nor a number |
| `Theme must be "Dark", "Light" or "Classic"` | Any other `Theme` |
| `Docking needs a docking build` | `Docking = true` with `imgui.luau` or `imgui_debug.luau` |
| `Addons must be an addon ...` | `Addons` holds something other than what an addon file returns |
| `the ... addon is from another release` | The addon and the bundle come from different releases |
| `another script runs ... their windows are drawn separately` (warning) | Two scripts loaded bundles that each have something the other lacks; load the same bundle in both to share |
