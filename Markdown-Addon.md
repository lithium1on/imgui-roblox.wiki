# Markdown addon

`markdown.luau` adds `ImGui.Markdown`: [imgui_markdown](https://github.com/enkisoftware/imgui_markdown) by Juliette
Foucaut and Doug Binks. It draws Markdown text (headings, emphasis, bullet lists, links and horizontal rules) in the
current window, wrapping to its width. It works with any of the four bundles and is 0.1 MB.

## Help text

```lua
local MarkdownAddon = loadstring(game:HttpGet("https://github.com/lithium1on/imgui-roblox/releases/latest/download/markdown.luau"))()
local ImGui = loadstring(game:HttpGet("https://github.com/lithium1on/imgui-roblox/releases/latest/download/imgui.luau"))()
ImGui.Init({ Addons = MarkdownAddon })

local HELP = [[
# My Script
Press **RightShift** to hide the windows.
## Links
  * [Documentation](https://github.com/lithium1on/imgui-roblox/wiki)
]]

ImGui.OnFrame(function()
	if ImGui.Begin("Help") then
		local link = ImGui.Markdown(HELP)
		if link then
			setclipboard(link) -- Roblox can't open a browser
		end
	end
	ImGui.End()
end)
```

A complete help window: [`examples/markdown_help.luau`](../blob/main/examples/markdown_help.luau).

## `ImGui.Markdown(text, config?)`

Draws `text` and returns the link that was clicked this frame, or `nil`. Hovering a link shows its address.

| `config` field | Default | |
|---|---|---|
| `H1`, `H2`, `H3` | the current font at 1.6x, 1.3x and 1.1x its size | `{ Font = ImGui.AddFont(...), Size = 24, Separator = true }`; deeper headings use `H3` |
| `LinkIcon` | `""` | Text shown before a link's address in its tooltip |
| `Flags` | `0` | `ImGui.MarkdownFormatFlags`, e.g. `GithubStyle` (drops extra blank lines, no line before headings, rules don't add space) |

Syntax, as imgui_markdown reads it: `#`, `##`, `###` headings; `*emphasis*` and `**strong**` (drawn in a different
color); lines starting with spaces or tabs and `*` are bullets; `[text](link)`; `___` is a horizontal rule; a blank
line starts a paragraph.

## Not available

- Images (`![alt](url)`): scripts can't draw textures.
- Custom format callbacks.
