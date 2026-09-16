# ImGuizmo addon

`imguizmo.luau` adds `ImGui.ImGuizmo`: [ImGuizmo](https://github.com/CedricGuillemet/ImGuizmo) by Cedric Guillemet, the
move, rotate and scale handles of 3D editors, drawn over the game. It works with any of the four bundles and is
0.5 MB.

## Moving a part

```lua
local GizmoAddon = loadstring(game:HttpGet("https://github.com/lithium1on/imgui-roblox/releases/latest/download/imguizmo.luau"))()
local ImGui = loadstring(game:HttpGet("https://github.com/lithium1on/imgui-roblox/releases/latest/download/imgui.luau"))()
ImGui.Init({ Addons = GizmoAddon })
local ImGuizmo = ImGui.ImGuizmo

local part = workspace.Baseplate -- any BasePart
ImGui.OnFrame(function()
	local changed, cframe = ImGuizmo.ManipulateCFrame(part.CFrame, ImGuizmo.OPERATION.TRANSLATE, ImGuizmo.MODE.WORLD)
	if changed then
		part.CFrame = cframe
	end
end)
```

A complete script with a window to switch between moving, rotating and scaling, local or world axes and snapping:
[`examples/gizmo.luau`](../blob/main/examples/gizmo.luau).

## Roblox helpers

| Function | |
|---|---|
| `ManipulateCFrame(cframe, operation, mode, options?)` | Draws the handles for a CFrame over the game and returns `changed, newCFrame, scale` (a `Vector3`) |
| `CFrameToMatrix(cframe, size?)` | A 16-number matrix; `size` (a `Vector3`) scales it |
| `MatrixToCFrame(matrix)` | `cframe, scale` |
| `ViewMatrix(camera)`, `ProjectionMatrix(camera, nearPlane?, farPlane?, aspect?)` | The camera's matrices for `Manipulate` and `DrawGrid` |

`ManipulateCFrame` options: `Camera` (default `workspace.CurrentCamera`), `Size` (the scale handles start from it: pass
the part's `Size` with `OPERATION.SCALE`, then apply the returned scale to `Size`), `Snap` (a number or `Vector3`: studs
when moving, degrees when rotating), `DrawList` (default: the foreground draw list), `NearPlane` and `FarPlane`.

## ImGuizmo's functions

Matrices are tables of 16 numbers, column-major like ImGuizmo's C++ API. `Manipulate` and `ViewManipulate` update the
tables you pass.

| Function | |
|---|---|
| `BeginFrame()` | Once per frame before the other calls, when you don't use `ManipulateCFrame` |
| `SetRect(x, y, width, height)`, `SetDrawlist(drawList?)`, `SetOrthographic(bool)`, `Enable(bool)` | The drawing area |
| `Manipulate(view, projection, operation, mode, matrix, snap?, localBounds?, boundsSnap?)` | Returns `changed, matrix, deltaMatrix` |
| `ViewManipulate(view, length, position, size, backgroundColor)` | The view cube; updates `view` |
| `DecomposeMatrixToComponents(matrix)` | `translation, rotation, scale` as `{ x, y, z }` tables, rotation in degrees |
| `RecomposeMatrixFromComponents(translation, rotation, scale)` | A matrix |
| `DrawGrid(view, projection, matrix, gridSize)`, `DrawCubes(view, projection, matrices)`, `DrawAxes(view, projection, matrices)` | |
| `IsOver(operation?)`, `IsUsing()`, `IsUsingAny()`, `IsUsingViewManipulate()`, `IsViewManipulateHovered()` | |
| `SetID(id)`, `PushID(id)`, `PopID()` | For several gizmos at once |
| `SetGizmoSizeClipSpace(size)`, `AllowAxisFlip(bool)`, `SetAxisLimit(value)`, `SetPlaneLimit(value)`, `SetAxisMask(x, y, z)` | |
| `GetStyle()` | `style.TranslationLineThickness = 4`, `style.Colors[ImGuizmo.COLOR.SELECTION] = Color3.new(1, 1, 0)` |

`ImGuizmo.OPERATION` has `TRANSLATE`, `ROTATE`, `SCALE`, `SCALEU`, `UNIVERSAL`, `BOUNDS` and the single-axis flags
(`TRANSLATE_X`, `ROTATE_SCREEN`, ...), combinable with `bit32.bor`. `ImGuizmo.MODE` has `LOCAL` and `WORLD`.
`ImGuizmo.COLOR` names the style colors.

## Notes

- The handles take mouse clicks but don't stop them reaching the game; check `ImGuizmo.IsUsing()` to skip your own
  click handling while dragging.
- Not available: `GraphEditor`, `ImSequencer`, `ImCurveEdit` and `ImGradient` from the same repository.
