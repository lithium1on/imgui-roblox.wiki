# IDE addon

`ide.luau` is an addon: a separate download that adds `ImGui.TextEditor`,
[ImGuiColorTextEdit](https://github.com/goossens/ImGuiColorTextEdit) by Johan A. Goossens. It is a code editor widget
with syntax highlighting, multiple cursors, undo/redo, find and replace, bracket matching, line folding and a minimap.
It works with any of the four bundles and adds nothing to the scripts that don't load it.

## A first editor

```lua
local IDE = loadstring(game:HttpGet("https://github.com/lithium1on/imgui-roblox/releases/latest/download/ide.luau"))()
local ImGui = loadstring(game:HttpGet("https://github.com/lithium1on/imgui-roblox/releases/latest/download/imgui.luau"))()
ImGui.Init({ Font = "Monospace", FontSize = 14, Addons = IDE })

local editor = ImGui.TextEditor.new()
editor:SetLanguage("Luau")
editor:SetText('print("hello")')

ImGui.OnFrame(function()
	ImGui.SetNextWindowSize(Vector2.new(500, 300), ImGui.Cond.FirstUseEver)
	if ImGui.Begin("Editor") then
		editor:Render("##code") -- fills the rest of the window
		if editor:IsTextChanged() then
			print("now", #editor:GetText(), "bytes")
		end
	end
	ImGui.End()
end)
```

A complete script with a toolbar, a status line and a Run button: [`examples/text_editor.luau`](../blob/main/examples/text_editor.luau).

- `ide.luau` is 2.6 MB and must come from the same release as the bundle; `Init` refuses an addon from another one.
  `Addons` also takes a list, for when there are more addons: `Addons = { IDE, Other }`.
- The editor puts every character in a cell as wide as `#`, so use a monospace font: `Font = "Monospace"` in `Init`,
  or `ImGui.PushFont(ImGui.AddFont("Monospace", 14), 14)` around `Render`.
- Lines and character indexes start at 0, as in the C++ API.
- The usual editor keys work once it has focus: typing, arrows with Shift to select, Ctrl+Z / Ctrl+Y, Ctrl+C / Ctrl+X /
  Ctrl+V, Ctrl+A and Ctrl+F for find and replace.
- `IDE.Languages` and `IDE.Colors` (also `ImGui.TextEditor.Languages` and `.Colors`) list the names the methods below take.

## Methods

The names are ImGuiColorTextEdit's own, so its [README](https://github.com/goossens/ImGuiColorTextEdit#readme) applies.

### Text and drawing

| Method | |
|---|---|
| `editor:Render(title, size?, childFlags?, windowFlags?)` | Draws the editor as a child window. `size` is a `Vector2`; 0 or a missing component fills the space. Returns whether the editor has keyboard focus |
| `editor:SetText(text)` / `editor:GetText()` | The whole text, UTF-8 |
| `editor:IsTextChanged()` | `true` once after the text changed (typing, paste, undo, `SetText`), as seen by the last `Render` |
| `editor:GetLineText(line)`, `editor:GetLineCount()`, `editor:IsEmpty()`, `editor:ClearText()` | |
| `editor:GetSectionText(startLine, startIndex, endLine, endIndex)` | |
| `editor:ReplaceSectionText(startLine, startIndex, endLine, endIndex, text)` | |
| `editor:SetFocus()` | Gives the editor keyboard focus at the next `Render` |

### Language and colors

| Method | |
|---|---|
| `editor:SetLanguage(name)` | One of `ImGui.TextEditor.Languages`: `"C"`, `"Cpp"`, `"Cs"`, `"AngelScript"`, `"Lua"`, `"Luau"`, `"Python"`, `"Glsl"`, `"Hlsl"`, `"Json"`, `"Markdown"`, `"Sql"`, or `nil` for plain text |
| `editor:GetLanguageName()`, `editor:HasLanguage()` | |
| `editor:SetPalette("Dark" or "Light")` | `"Dark"` is the default |
| `editor:SetPaletteColor(name, color, alpha?)` / `editor:GetPaletteColor(name)` | `name` is one of `ImGui.TextEditor.Colors` (`"Keyword"`, `"String"`, `"Comment"`, `"Background"`, `"Selection"`, `"LineNumber"`, ...); `color` is `ImGui.COL32(r, g, b, a)` or a `Color3` |

`"Luau"` is ImGuiColorTextEdit's Lua definition plus `continue`, `export`, backtick strings and Roblox globals
(`game`, `workspace`, `Instance`, `Vector3`, `task`, ...).

### Options

Each has a getter: `SetTabSize` / `GetTabSize`, `SetReadOnlyEnabled` / `IsReadOnlyEnabled`, and so on.

| Setter | Default |
|---|---|
| `SetTabSize(n)`, `SetInsertSpacesOnTabs(bool)` | 4, false |
| `SetLineSpacing(scale)` | 1 |
| `SetReadOnlyEnabled(bool)`, `SetOverwriteEnabled(bool)` | false, false |
| `SetAutoIndentEnabled(bool)`, `SetCompletePairedGlyphs(bool)` | true, true |
| `SetWordWrapEnabled(bool)`, `SetLineFoldingEnabled(bool)` | false, false |
| `SetShowLineNumbersEnabled(bool)`, `SetShowMatchingBrackets(bool)` | true, true |
| `SetShowWhitespacesEnabled(bool)`, `SetShowSpacesEnabled(bool)`, `SetShowTabsEnabled(bool)` | true: spaces show as dots and tabs as arrows |
| `SetShowMiniMapEnabled(bool)`, `SetMiniMapColumns(n)`, `SetShowScrollbarMiniMapEnabled(bool)` | false, 0, true |
| `SetShowPanScrollIndicatorEnabled(bool)`, `SetCaretsVisible(bool)` | true, true |
| `SetMiddleMousePanMode()` / `SetMiddleMouseScrollMode()` (getter `IsMiddleMousePanMode()`) | pan |
| `SetLineNumberLeftMargin(n)`, `SetDecorationLeftMargin(n)`, `SetTextLeftMargin(n)` | 1, 1, 2 (in characters) |

### Cursors and selections

| Method | |
|---|---|
| `editor:SetCursor(line, index)` | Moves the cursor there and scrolls to it at the next `Render` |
| `editor:GetMainCursorPosition()`, `editor:GetCurrentCursorPosition()`, `editor:GetCursorPosition(cursor)` | Return `line, index` |
| `editor:GetMainCursorSelection()`, `editor:GetCurrentCursorSelection()`, `editor:GetCursorSelection(cursor)` | Return `startLine, startIndex, endLine, endIndex` |
| `editor:GetCursorText(cursor)`, `editor:GetNumberOfCursors()` | |
| `editor:SelectAll()`, `editor:SelectLine(line)`, `editor:SelectLines(startLine, endLine)`, `editor:SelectRegion(startLine, startIndex, endLine, endIndex)` | |
| `editor:SelectToBrackets(includeBrackets?)`, `editor:GrowSelections()`, `editor:ShrinkSelections()`, `editor:ClearCursors()` | |
| `editor:AnyCursorHasSelection()`, `editor:AllCursorsHaveSelection()`, `editor:MainCursorHasSelection()`, `editor:CurrentCursorHasSelection()` | |
| `editor:IsMousePosOverGlyph(pos)`, `editor:IsMousePosOverTextArea(pos)`, `editor:GetDocPosAtMousePos(pos)`, `editor:GetWordAtMousePos(pos)` | `pos` from `ImGui.GetMousePos()` |

### Editing, find and replace

| Method | |
|---|---|
| `editor:Undo()`, `editor:Redo()`, `editor:CanUndo()`, `editor:CanRedo()`, `editor:GetUndoIndex()` | |
| `editor:Cut()`, `editor:Copy()`, `editor:Paste()` | |
| `editor:IndentLines()`, `editor:DeindentLines()`, `editor:MoveUpLines()`, `editor:MoveDownLines()`, `editor:ToggleComments()` | |
| `editor:SelectionToLowerCase()`, `editor:SelectionToUpperCase()`, `editor:StripTrailingWhitespaces()`, `editor:TabsToSpaces()`, `editor:SpacesToTabs()` | |
| `editor:SelectFirstOccurrenceOf(text, caseSensitive?, wholeWord?)`, `SelectNextOccurrenceOf`, `SelectAllOccurrencesOf` | `caseSensitive` defaults to true. `SelectAllOccurrencesOf` makes one cursor per match |
| `editor:AddNextOccurrence(wholeWord?)`, `editor:SelectAllOccurrences(wholeWord?)` | Like Ctrl+D in code editors |
| `editor:ReplaceTextInCurrentCursor(text)`, `editor:ReplaceTextInAllCursors(text)` | |
| `editor:OpenFindReplaceWindow()`, `editor:CloseFindReplaceWindow()`, `editor:FindNext()`, `editor:FindAll()`, `editor:HasFindString()` | |
| `editor:SetFindButtonLabel(text)`, `SetFindAllButtonLabel`, `SetReplaceButtonLabel`, `SetReplaceAllButtonLabel` | Translate the find window |

### Markers, squiggles, folding and scrolling

| Method | |
|---|---|
| `editor:AddMarker(line, lineNumberColor, textColor, lineNumberTooltip, textTooltip)`, `editor:ClearMarkers()`, `editor:HasMarkers()` | Colors a line, e.g. for errors or breakpoints |
| `editor:AddSquiggle(startLine, startIndex, endLine, endIndex, kind, color, tooltip)`, `editor:ClearSquiggles()`, `editor:HasSquiggles()` | A wavy underline; `ClearSquiggles(startLine, startIndex, endLine, endIndex)` clears a region |
| `editor:FoldAroundLine(line)`, `editor:UnfoldAroundLine(line)`, `editor:ToggleAtLine(line)`, `editor:UnfoldAll()` | With `SetLineFoldingEnabled(true)` |
| `editor:IsLineFoldable(line)`, `editor:IsLineFolded(line)`, `editor:IsLineVisible(line)`, `editor:IsLineHidden(line)` | |
| `editor:ScrollToLine(line, alignment?)` | `alignment`: `"Top"`, `"Middle"` (default) or `"Bottom"` |
| `editor:GetFirstVisibleRow()`, `editor:GetLastVisibleRow()`, `editor:GetFirstVisibleColumn()`, `editor:GetLastVisibleColumn()` | |
| `editor:GetLineHeight()`, `editor:GetGlyphWidth()` | In pixels |

## Lifetime

- `editor:Destroy()` frees an editor. `ImGui.Shutdown()` frees every editor the script created.
- Calling a freed editor raises an error; `editor:IsValid()` checks first.
- When [scripts share a context](Init-Options-and-Render-Modes#several-scripts-at-once), a script's addons are linked
  into the context it joins, even when the first script loaded none. When the scripts move to a bundle with more
  features, editors move too: the text, the cursor and everything set with a setter, language and colors included.
  Undo history, markers and squiggles start over.

## Not available

- Autocomplete, and the callbacks for custom carets, line numbers, decorations, context menus and hover tooltips.
- Custom language definitions.
- The TextDiff viewer.
