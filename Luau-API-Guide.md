# Luau API guide

Every public `ImGui::` function that can be expressed in Luau is generated from
[dear_bindings](https://github.com/dearimgui/dear_bindings) metadata for Dear ImGui v1.92.9b: 454 functions, named like the
C++ API. Dear ImGui's own documentation, the comments in
[imgui.h](https://github.com/ocornut/imgui/blob/v1.92.9b/imgui.h) and the demo window (`ImGui.ShowDemoWindow()`, with
Tools > Item Picker) apply as they are; this page covers how calls translate to Luau.

## The rules

| C++ | Luau |
|---|---|
| `ImVec2` | `Vector2` (or `{x, y}`) |
| `ImVec4` | `Color3` or `{x, y, z, w}` |
| `bool*`, `int*`, `float*`, `double*` | pass the value; the updated value is returned after the function's own result |
| `out_*` pointers (`ColorConvertRGBtoHSV`) | not parameters; returned |
| `float[N]`, `int[N]` (`ColorEdit4`, `DragFloat3`) | a table, updated in place and returned (`Color3` also accepted) |
| `char* buf, size_t buf_size` (`InputText`) | a string; the edited string is returned. An optional last argument sets the capacity (default 1024 bytes) |
| `const char* items[]` + count | an array of strings |
| `const float* values` + count (`PlotLines`) | an array of numbers |
| format string + `...` (`Text`, `SetTooltip`) | `string.format` arguments |
| enums and flags | `ImGui.WindowFlags.NoTitleBar`, `ImGui.Col.Text`, `ImGui.Key.F`, `ImGui.Cond.Always`, ... |
| `ImDrawList*`, `ImGuiStyle*`, `ImGuiIO*`, `ImGuiViewport*`, `ImGuiStorage*`, `ImGuiPayload*` | handles with methods (`drawList:AddLine(...)`) and fields (`io.Framerate`) |
| default arguments | optional, as in C++ |
| overloads | dear_bindings adds a suffix (`PushIDInt`, `SelectableBoolPtr`); the plain C++ name maps to the first one |

## Values that change

Widgets return whether they were used, followed by the new value. Keep the value and pass it back every frame:

```lua
local state = { volume = 0.5, muted = false, name = "player", color = { 1, 0.4, 0.2, 1 } }

ImGui.OnFrame(function()
	if ImGui.Begin("Settings") then
		local changed
		changed, state.volume = ImGui.SliderFloat("Volume", state.volume, 0, 1)
		if changed then
			print("volume", state.volume)
		end
		local _
		_, state.muted = ImGui.Checkbox("Muted", state.muted)
		_, state.name = ImGui.InputText("Name", state.name)
		_, state.color = ImGui.ColorEdit4("Color", state.color)
	end
	ImGui.End()
end)
```

## Windows

```lua
local open = true
ImGui.SetNextWindowPos(Vector2.new(100, 100), ImGui.Cond.FirstUseEver)
ImGui.SetNextWindowSize(Vector2.new(400, 300), ImGui.Cond.FirstUseEver)
local flags = bit32.bor(ImGui.WindowFlags.NoCollapse, ImGui.WindowFlags.MenuBar)
local visible
visible, open = ImGui.Begin("Tools", open, flags) -- pass open to get a close button
if visible then
	-- contents
end
ImGui.End() -- always, even when Begin returned false
```

Child regions scroll on their own: `ImGui.BeginChild("log", Vector2.new(0, 150), ImGui.ChildFlags.Borders)` ...
`ImGui.EndChild()` (also always called).

To end your script when its window is closed, call `ImGui.Shutdown()` right there. Inside `OnFrame` it waits for the
frame to finish, then removes every drawing, the input hooks and the frame loop:

```lua
if not open then
	ImGui.Shutdown()
end
```

## Labels and IDs

Dear ImGui identifies widgets by their label. Two buttons called "Delete" in the same window are the same widget, so:

```lua
ImGui.Button("Delete##first")   -- shows "Delete", ID includes "##first"
ImGui.Button("Delete##second")
ImGui.SliderFloat("##hidden", value, 0, 1) -- no visible label

for index, item in items do
	ImGui.PushID(index) -- or ImGui.PushID(item.name)
	if ImGui.Button("Remove") then
		table.remove(items, index)
	end
	ImGui.PopID()
end
```

## Common widgets

```lua
ImGui.Text("Health: %d / %d", health, maxHealth)
ImGui.TextColored(Color3.new(1, 0.3, 0.3), "Low health")
ImGui.TextWrapped("A long paragraph wraps at the window's edge.")
ImGui.BulletText("Bullet")
ImGui.SeparatorText("Section")

if ImGui.Button("Run") then end
ImGui.SameLine()
if ImGui.SmallButton("?") then end

local _
_, state.count = ImGui.SliderInt("Count", state.count, 1, 10)
_, state.speed = ImGui.DragFloat("Speed", state.speed, 0.1, 0, 100)
_, state.amount = ImGui.InputInt("Amount", state.amount)
_, state.position = ImGui.DragFloat3("Position", state.position) -- { x, y, z }

_, state.mode = ImGui.Combo("Mode", state.mode, { "Off", "Boxes", "Tracers" }) -- index starts at 0
_, state.item = ImGui.ListBox("Items", state.item, { "One", "Two", "Three" })
if ImGui.RadioButton("First", state.choice == 0) then state.choice = 0 end
ImGui.SameLine()
if ImGui.RadioButton("Second", state.choice == 1) then state.choice = 1 end
if ImGui.Selectable("Row", state.selected == 1) then state.selected = 1 end

_, state.notes = ImGui.InputTextMultiline("Notes", state.notes, Vector2.new(-1, 80), 0, 4096) -- 4096-byte capacity
_, state.search = ImGui.InputTextWithHint("##search", "Search...", state.search)

ImGui.ProgressBar(0.6, Vector2.new(-1, 0))
ImGui.PlotLines("FPS", fpsHistory, 0, nil, 0, 120, Vector2.new(0, 60))
```

## Trees, headers and tabs

```lua
if ImGui.CollapsingHeader("Advanced") then
	-- no TreePop for headers
end

if ImGui.TreeNode("Players") then
	ImGui.Text("...")
	ImGui.TreePop() -- only when TreeNode returned true
end

if ImGui.BeginTabBar("tabs") then
	if ImGui.BeginTabItem("Main") then
		ImGui.Text("First tab")
		ImGui.EndTabItem()
	end
	if ImGui.BeginTabItem("Settings") then
		ImGui.EndTabItem()
	end
	ImGui.EndTabBar()
end
```

## Menus, popups and tooltips

```lua
if ImGui.BeginMenuBar() then -- in a window with ImGui.WindowFlags.MenuBar
	if ImGui.BeginMenu("File") then
		if ImGui.MenuItem("Save", "Ctrl+S") then save() end
		local _
		_, state.autosave = ImGui.MenuItemBoolPtr("Autosave", nil, state.autosave)
		ImGui.EndMenu()
	end
	ImGui.EndMenuBar()
end

if ImGui.Button("Reset...") then
	ImGui.OpenPopup("Confirm reset")
end
if ImGui.BeginPopupModal("Confirm reset", nil, ImGui.WindowFlags.AlwaysAutoResize) then
	ImGui.Text("Reset every setting?")
	if ImGui.Button("Yes") then
		reset()
		ImGui.CloseCurrentPopup()
	end
	ImGui.SameLine()
	if ImGui.Button("No") then
		ImGui.CloseCurrentPopup()
	end
	ImGui.EndPopup()
end

ImGui.Button("Hover me")
if ImGui.IsItemHovered() then
	ImGui.SetTooltip("Explains the button")
end
```

## Tables

```lua
if ImGui.BeginTable("players", 3, bit32.bor(ImGui.TableFlags.Borders, ImGui.TableFlags.RowBg)) then
	ImGui.TableSetupColumn("Name")
	ImGui.TableSetupColumn("Health")
	ImGui.TableSetupColumn("Team")
	ImGui.TableHeadersRow()
	for _, player in players do
		ImGui.TableNextRow()
		ImGui.TableNextColumn()
		ImGui.Text("%s", player.Name)
		ImGui.TableNextColumn()
		ImGui.Text("%d", player.Health)
		ImGui.TableNextColumn()
		ImGui.Text("%s", player.Team)
	end
	ImGui.EndTable()
end
```

## Drawing your own shapes

Draw lists are handles; colors are packed with `ImGui.COL32(r, g, b, a)` (0–255, alpha defaults to 255).

```lua
local drawList = ImGui.GetWindowDrawList()      -- clipped to the current window
local origin = ImGui.GetCursorScreenPos()
drawList:AddRectFilled(origin, origin + Vector2.new(120, 20), ImGui.COL32(80, 160, 255), 4)
drawList:AddCircleFilled(origin + Vector2.new(140, 10), 8, ImGui.COL32(255, 80, 80))
drawList:AddLine(origin, origin + Vector2.new(160, 20), ImGui.COL32(255, 255, 255), 2)
drawList:AddText(origin + Vector2.new(0, 24), ImGui.COL32(255, 255, 0), "label")
ImGui.Dummy(Vector2.new(0, 44)) -- reserve the space

local overlay = ImGui.GetForegroundDrawList()   -- over every window, e.g. for ESP-style overlays
overlay:AddRect(Vector2.new(10, 10), Vector2.new(200, 100), ImGui.COL32(0, 255, 0), 0, 2) -- rounding, thickness
```

## Style, colors and fonts

```lua
local style = ImGui.GetStyle()
style.WindowRounding = 6
style.FrameRounding = 4
style.Colors[ImGui.Col.WindowBg] = { 0.08, 0.08, 0.10, 0.95 }
ImGui.StyleColorsLight() -- or pass Theme = "Light" to Init

ImGui.PushStyleColor(ImGui.Col.Button, ImGui.COL32(200, 60, 60))
ImGui.Button("Danger")
ImGui.PopStyleColor(1)

local big = ImGui.AddFont("UI", 22) -- after Init; up to 8 fonts
ImGui.PushFont(big, 22)
ImGui.Text("Title")
ImGui.PopFont()
```

Handle fields read and write Dear ImGui's memory directly: `ImGui.GetIO().Framerate`, `ImGui.GetIO().DeltaTime`,
`style.ItemSpacing = Vector2.new(8, 6)`. Array fields such as `style.Colors` are indexed from 0 with the enum values.
When several scripts share a context, each script has its own style: `ImGui.GetStyle()` and the `StyleColors`
functions change the calling script's windows only.

## Keyboard and mouse

```lua
if ImGui.IsKeyPressed(ImGui.Key.F) and not ImGui.WantTextInput() then
	toggle()
end
local mouse = ImGui.GetMousePos()
if ImGui.WantCaptureMouse() then
	-- the mouse is over a Dear ImGui window: ignore it in game logic
end
```

## Saving window layout

```lua
ImGui.Init({ IniSettings = if isfile("imgui.ini") then readfile("imgui.ini") else nil })
task.spawn(function()
	while ImGui.IsInitialized() do
		task.wait(5)
		writefile("imgui.ini", ImGui.SaveIniSettings())
	end
end)
```

## Docking

Only in `docking.luau` and `docking_debug.luau` (`ImGui.HasDocking` is `true` there). Docking is on by default: drag a
window by its title bar onto another window, or onto a dockspace, to dock it.

```lua
ImGui.OnFrame(function()
	-- The whole screen becomes a dock target; PassthruCentralNode keeps the game visible where nothing is docked
	local dockspace = ImGui.DockSpaceOverViewport(0, nil, ImGui.DockNodeFlags.PassthruCentralNode)

	ImGui.SetNextWindowDockID(dockspace, ImGui.Cond.FirstUseEver) -- docked the first time only
	if ImGui.Begin("Players") then
		ImGui.Text("docked: %s", tostring(ImGui.IsWindowDocked()))
	end
	ImGui.End()
end)
```

- `ImGui.DockSpace(ImGui.GetID("MyDockspace"), Vector2.new(0, 0))` makes a dock target inside one of your windows.
- `ImGui.IsWindowDocked()` and `ImGui.GetWindowDockID()` describe the current window.
- Dock layouts are part of the `.ini` data from `ImGui.SaveIniSettings()`, so they can be saved like window positions.
- `ImGui.Init({ Docking = false })` turns docking off in a docking build: dragging a window no longer docks it and
  `DockSpace()` makes no dock target. Explicit `SetNextWindowDockID` calls still apply, as in Dear ImGui itself.
- Multi-viewports (dragging a window outside the Roblox window) aren't available.

## Addons

Addons add more C++ libraries, each with its own page:

| Addon | Adds |
|---|---|
| [IDE](IDE-Addon) | `ImGui.TextEditor`, a code editor with syntax highlighting, undo/redo and find and replace ([ImGuiColorTextEdit](https://github.com/goossens/ImGuiColorTextEdit)) |
| [ImPlot](ImPlot-Addon) | `ImGui.ImPlot`, interactive plots under ImPlot's names |
| [ImGuizmo](ImGuizmo-Addon) | `ImGui.ImGuizmo`, move, rotate and scale handles, with `ManipulateCFrame` for parts |
| [ImNodes](ImNodes-Addon) | `ImGui.ImNodes`, a node editor under imnodes' names |
| [Markdown](Markdown-Addon) | `ImGui.Markdown(text)`, which returns the clicked link |
| [Notify](Notify-Addon) | `ImGui.InsertNotification` and `ImGui.RenderNotifications`, toasts |

## Not available

- C callbacks: `InputText` callbacks, getter-based `PlotLines`/`Combo`/`ListBox`, draw list callbacks.
- `Image`, `ImageButton` and draw list images: neither render mode can draw textures.
- The generic `*Scalar` functions (`DragScalar`, `InputScalar`, ...): use the typed ones (`DragFloat`, `InputInt`, ...).
- 64-bit selection user data (`SetNextItemSelectionUserData`).

`build/full/gen/skipped.txt` in a local build lists every skipped function and why.
