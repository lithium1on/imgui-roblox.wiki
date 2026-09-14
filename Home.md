# Dear ImGui for Roblox

The real [Dear ImGui](https://github.com/ocornut/imgui) v1.92.9b, compiled to Luau, for Roblox executors. It draws with
Potassium's DrawingImmediate or any executor's Drawing library and reads input from `UserInputService`.

## Pages

| Page | What's in it |
|---|---|
| [Getting started](Getting-Started) | Downloading the bundle, loading it, your first window, re-running scripts |
| [Init options & render modes](Init-Options-and-Render-Modes) | Every `ImGui.Init` option, DrawingImmediate vs Drawing, fonts and text measurement, custom renderers, errors |
| [Luau API guide](Luau-API-Guide) | How Dear ImGui's C++ API maps to Luau, with examples for common widgets |
| [Building & internals](Building-and-Internals) | Building from source on Windows, macOS and Linux, and how the project works |

## At a glance

```lua
local ImGui = loadstring(game:HttpGet("https://github.com/lithium1on/imgui-roblox/releases/latest/download/imgui_debug.luau"))()
ImGui.Init({ Font = "Monospace", FontSize = 14 })

ImGui.OnFrame(function()
	ImGui.ShowDemoWindow()
end)
```

- Downloads: [latest release](../releases/latest): `imgui.luau` (3.1 MB), `imgui_debug.luau` (4.6 MB, with the demo
  window and debug tools), `docking.luau` (3.6 MB, docking branch) and `docking_debug.luau` (5.3 MB).
- Source, issues and license: [repository](../).
