# Dear ImGui for Roblox

The real [Dear ImGui](https://github.com/ocornut/imgui) v1.92.9b, compiled to Luau, for Roblox executors. It draws with
Potassium's DrawingImmediate or any executor's Drawing library and reads input from `UserInputService`.

## Pages

| Page | What's in it |
|---|---|
| [Getting started](Getting-Started) | Picking and loading a bundle, your first window, re-running scripts |
| [Init options & render modes](Init-Options-and-Render-Modes) | Every `ImGui.Init` option, DrawingImmediate vs Drawing, fonts and text measurement, several scripts at once, custom renderers, errors |
| [Luau API guide](Luau-API-Guide) | How Dear ImGui's C++ API maps to Luau, with examples for common widgets |
| [Text editor](Text-Editor) | The ImGuiColorTextEdit addon: `ImGui.TextEditor` and its methods |
| [Building & internals](Building-and-Internals) | Building from source on Windows, macOS and Linux, and how the project works |

## At a glance

```lua
local ImGui = loadstring(game:HttpGet("https://github.com/lithium1on/imgui-roblox/releases/latest/download/imgui_debug.luau"))()
ImGui.Init({ Font = "Monospace", FontSize = 14 })

ImGui.OnFrame(function()
	ImGui.ShowDemoWindow()
end)
```

- Downloads: [latest release](../releases/latest): `imgui.luau` (3.1 MB), `imgui_editor.luau` (4.3 MB,
  with the text editor), `imgui_debug.luau` (5.8 MB, with the demo window, debug tools and text editor), and
  the same three from the docking branch: `docking.luau` (3.7 MB), `docking_editor.luau` (4.8 MB)
  and `docking_debug.luau` (6.4 MB).
- Source, issues and license: [repository](../).
