# Dear ImGui for Roblox

The real [Dear ImGui](https://github.com/ocornut/imgui) v1.93.1, compiled to Luau for Roblox. It draws with Studio UI instances, DrawingImmediate, or Drawing and reads input from `UserInputService`.

## Pages

| Page | What's in it |
|---|---|
| [Getting started](Getting-Started) | Picking and loading a bundle, your first window, re-running scripts |
| [Init options & render modes](Init-Options-and-Render-Modes) | Every `ImGui.Init` option, Studio, DrawingImmediate and Drawing, fonts and text measurement, addons, several scripts at once, custom renderers, errors |
| [Luau API guide](Luau-API-Guide) | How Dear ImGui's C++ API maps to Luau, with examples for common widgets |
| [IDE addon](IDE-Addon) | `ide.luau`: `ImGui.TextEditor` and its methods |
| [ImPlot addon](ImPlot-Addon) | `implot.luau`: `ImGui.ImPlot`, interactive plots |
| [ImGuizmo addon](ImGuizmo-Addon) | `imguizmo.luau`: `ImGui.ImGuizmo`, move, rotate and scale handles over the game |
| [ImNodes addon](ImNodes-Addon) | `imnodes.luau`: `ImGui.ImNodes`, a node editor |
| [Markdown addon](Markdown-Addon) | `markdown.luau`: `ImGui.Markdown`, Markdown text |
| [Notify addon](Notify-Addon) | `notify.luau`: toast notifications |
| [Building & internals](Building-and-Internals) | Building from source on Windows, macOS and Linux, and how the project works |

## At a glance

```lua
local ImGui = loadstring(game:HttpGet("https://github.com/lithium1on/imgui-roblox/releases/latest/download/imgui_debug.luau"))()
ImGui.Init({ Font = "Monospace", FontSize = 14 })

ImGui.OnFrame(function()
	ImGui.ShowDemoWindow()
end)
```

- Downloads: [latest release](../releases/latest): `imgui.luau` (2.85 MB), `imgui_debug.luau` (3.99 MB, with
  the demo window and debug tools), `docking.luau` (3.28 MB, docking branch), `docking_debug.luau`
  (4.49 MB), and addons for any of them: [IDE](IDE-Addon), [ImPlot](ImPlot-Addon), [ImGuizmo](ImGuizmo-Addon),
  [ImNodes](ImNodes-Addon), [Markdown](Markdown-Addon) and [Notify](Notify-Addon).
- Source, issues and license: [repository](../).
