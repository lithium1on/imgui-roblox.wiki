# Getting started

## 1. Pick a bundle

Both files are on the [latest release](../releases/latest) page.

| File | Size | Use it when |
|---|---|---|
| `imgui.luau` | 3.1 MB | most scripts: every widget, without the demo window and debug tools |
| `imgui_debug.luau` | 4.6 MB | learning or debugging: adds `ImGui.ShowDemoWindow()`, which shows every widget with its code, and the Metrics/Debugger |
| `docking.luau` | 3.6 MB | windows that dock into each other and into dockspaces (Dear ImGui's docking branch) |
| `docking_debug.luau` | 5.3 MB | docking plus the demo window and debug tools |

## 2. Load it

Load the latest release straight from GitHub:

```lua
local ImGui = loadstring(game:HttpGet("https://github.com/lithium1on/imgui-roblox/releases/latest/download/imgui.luau"))()
```

For another build, change the file name at the end of the URL to `imgui_debug.luau`, `docking.luau` or
`docking_debug.luau`. `releases/latest` always points at the newest release.

## 3. Initialize

```lua
ImGui.Init({ Font = "Monospace", FontSize = 14 })
```

`Init` picks the render mode by itself: **DrawingImmediate** when `DrawingImmediate` exists (Potassium), otherwise
**Drawing**. To choose, pass `RenderMode = "DrawingImmediate"` or `RenderMode = "Drawing"`. Every option is described on
[Init options & render modes](Init-Options-and-Render-Modes).

## 4. Draw a window every frame

Dear ImGui is immediate mode: your UI code runs every frame and describes what is on screen right now. Put it in
`ImGui.OnFrame`:

```lua
local state = { enabled = false, speed = 16, name = "" }
local open = true

ImGui.OnFrame(function()
	if not open then
		return
	end
	ImGui.SetNextWindowSize(Vector2.new(320, 180), ImGui.Cond.FirstUseEver)
	local visible
	visible, open = ImGui.Begin("My script", open) -- the X button sets open to false
	if visible then
		local _
		_, state.enabled = ImGui.Checkbox("Enabled", state.enabled)
		_, state.speed = ImGui.SliderFloat("Speed", state.speed, 0, 100)
		_, state.name = ImGui.InputText("Name", state.name)
		if ImGui.Button("Apply") then
			print("applying", state.enabled, state.speed, state.name)
		end
	end
	ImGui.End() -- always call End, even when Begin returned false
end)
```

Widgets return whether they changed, then their new value: keep the value in a variable or table and pass it back next
frame. The [Luau API guide](Luau-API-Guide) explains the conventions.

## 5. Show and hide it with a key

```lua
local shown = true
game:GetService("UserInputService").InputBegan:Connect(function(input)
	if input.KeyCode == Enum.KeyCode.RightShift then
		shown = not shown
	end
end)

ImGui.OnFrame(function()
	if not shown then
		return
	end
	-- windows here
end)
```

## Running your script again

Each `loadstring` creates a new, separate copy of Dear ImGui. Shut the previous one down first, or its windows stay on
screen:

```lua
local env = getgenv()
if env.MyImGui then
	env.MyImGui.Shutdown()
end
local ImGui = loadstring(game:HttpGet("https://github.com/lithium1on/imgui-roblox/releases/latest/download/imgui.luau"))()
env.MyImGui = ImGui
ImGui.Init({ Font = "Monospace", FontSize = 14 })
```

`ImGui.Shutdown()` disconnects the frame loop and input, removes every drawing and frees the context.

## Something looks wrong?

| Problem | What to do |
|---|---|
| An error starting with `[ImGui]` when calling `Init` | The message names the option; see the error table on [Init options & render modes](Init-Options-and-Render-Modes#errors) |
| Nothing is drawn | Check `ImGui.RenderMode` after `Init`, and that `ImGui.End()` is called for every `ImGui.Begin` |
| Text runs past a window's edge | Print `ImGui.GetTextMetricsInfo()` (see [Fonts](Init-Options-and-Render-Modes#fonts)); the full example shows it under "Text metrics" |
| The camera zooms while scrolling a window | The input blocker could not be placed; `Init` warns about it in the console |
| Frame rate drops | `ImGui.GetFrameStats()` shows where the time goes; the demo window with many sections open is heavy, your own UI is usually far lighter |

More scripts to start from are in [`examples/`](../tree/main/examples): a hello world, a widget tour, a custom theme,
a docking layout, a stats overlay, settings that persist between runs, a player list, a console and a complete demo.
