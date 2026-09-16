# ImNodes addon

`imnodes.luau` adds `ImGui.ImNodes`: [imnodes](https://github.com/Nelarius/imnodes) by Johann Muszynski, an
immediate-mode node editor with pins, links, selection, panning and a minimap. It works with any of the four bundles and
is 0.4 MB.

imnodes is used rather than ImNodeFlow: ImNodeFlow defines each node type as a C++ class, which a Luau script can't
write, while imnodes lets the script describe its nodes every frame like any other Dear ImGui widget.

## A first graph

```lua
local NodesAddon = loadstring(game:HttpGet("https://github.com/lithium1on/imgui-roblox/releases/latest/download/imnodes.luau"))()
local ImGui = loadstring(game:HttpGet("https://github.com/lithium1on/imgui-roblox/releases/latest/download/imgui.luau"))()
ImGui.Init({ Addons = NodesAddon })
local ImNodes = ImGui.ImNodes

local links = {}
ImGui.OnFrame(function()
	if ImGui.Begin("Graph") then
		ImNodes.BeginNodeEditor()

		ImNodes.BeginNode(1)
		ImNodes.BeginNodeTitleBar()
		ImGui.Text("Source")
		ImNodes.EndNodeTitleBar()
		ImNodes.BeginOutputAttribute(2)
		ImGui.Text("out")
		ImNodes.EndOutputAttribute()
		ImNodes.EndNode()

		ImNodes.BeginNode(3)
		ImNodes.BeginInputAttribute(4)
		ImGui.Text("in")
		ImNodes.EndInputAttribute()
		ImNodes.EndNode()

		for id, link in links do
			ImNodes.Link(id, link[1], link[2])
		end
		ImNodes.EndNodeEditor()

		local created, from, to = ImNodes.IsLinkCreated()
		if created then
			table.insert(links, { from, to })
		end
	end
	ImGui.End()
end)
```

A calculator graph with nodes to add, links to create and remove, and a minimap:
[`examples/node_graph.luau`](../blob/main/examples/node_graph.luau).

## Conventions

- Node, attribute (pin) and link ids are numbers you choose; ids must be unique within an editor.
- Queries such as `IsLinkCreated` go after `EndNodeEditor`, and return their out parameters as extra values.
- Enums without the `ImNodes` prefix: `ImNodes.Col`, `StyleVar`, `StyleFlags`, `PinShape`, `AttributeFlags`,
  `MiniMapLocation`. `ImNodes.Modifier` has `None`, `Ctrl`, `Shift`, `Alt` and `Super`.

## Functions

| Function | |
|---|---|
| `BeginNodeEditor()` / `EndNodeEditor()` | |
| `BeginNode(id)` / `EndNode()`, `BeginNodeTitleBar()` / `EndNodeTitleBar()` | |
| `BeginInputAttribute(id, shape?)`, `BeginOutputAttribute(id, shape?)`, `BeginStaticAttribute(id)` and their `End` | `shape`: `ImNodes.PinShape`, `CircleFilled` by default |
| `Link(id, startAttributeId, endAttributeId)` | Every frame for each link |
| `MiniMap(fraction?, location?)` | Before `EndNodeEditor` |
| `SetNodeGridSpacePos(id, pos)`, `SetNodeEditorSpacePos`, `SetNodeScreenSpacePos` and the `Get` versions | `Vector2` |
| `GetNodeDimensions(id)`, `SetNodeDraggable(id, bool)`, `SnapNodeToGrid(id)` | |
| `IsLinkCreated()` | `created, startAttribute, endAttribute, fromSnap` |
| `IsLinkCreatedWithNodes()` | `created, startNode, startAttribute, endNode, endAttribute, fromSnap` |
| `IsLinkDestroyed()` | `destroyed, linkId` (Ctrl+click with `LinkDetachWithModifierClick`) |
| `IsLinkStarted()`, `IsLinkDropped(includingDetached?)` | `bool, attributeId` |
| `IsNodeHovered()`, `IsLinkHovered()`, `IsPinHovered()`, `IsAnyAttributeActive()` | `bool, id` |
| `IsEditorHovered()`, `IsAttributeActive()` | |
| `NumSelectedNodes()`, `GetSelectedNodes()`, `SelectNode(id)`, `IsNodeSelected(id)`, `ClearNodeSelection(id?)` | And the `Link` versions |
| `EditorContextCreate()`, `EditorContextSet(editor or nil)`, `EditorContextFree(editor)` | Separate editors; the script's editors are freed when it shuts down |
| `EditorContextGetPanning()`, `EditorContextResetPanning(pos)`, `EditorContextMoveToNode(id)` | |
| `SaveCurrentEditorStateToIniString()`, `LoadCurrentEditorStateFromIniString(text)` | Node positions and panning, e.g. for `writefile` |
| `PushColorStyle(ImNodes.Col.X, color)`, `PopColorStyle()`, `PushStyleVar(ImNodes.StyleVar.X, value)`, `PopStyleVar(count?)` | |
| `StyleColorsDark()`, `StyleColorsClassic()`, `StyleColorsLight()`, `PushAttributeFlag(flag)`, `PopAttributeFlag()` | |
| `GetIO()` | `io.LinkDetachWithModifierClick = ImNodes.Modifier.Ctrl`; also `EmulateThreeButtonMouse`, `MultipleSelectModifier`, `AltMouseButton`, `AutoPanningSpeed` |

## Not available

- The minimap hover callback, and saving state straight to files (use the string functions with `writefile`).
- When scripts move to a fuller bundle, editors from `EditorContextCreate` keep their node positions and panning (not their
  selection); the default editor starts over.
