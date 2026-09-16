# Notify addon

`notify.luau` adds toast notifications: [ImGuiNotify](https://github.com/TyomaVader/ImGuiNotify). Toasts slide in at the
bottom-right corner, stack, fade out after a delay and can have a button. It works with any of the four bundles and is
0.1 MB.

## Toasts

```lua
local NotifyAddon = loadstring(game:HttpGet("https://github.com/lithium1on/imgui-roblox/releases/latest/download/notify.luau"))()
local ImGui = loadstring(game:HttpGet("https://github.com/lithium1on/imgui-roblox/releases/latest/download/imgui.luau"))()
ImGui.Init({ Addons = NotifyAddon })

ImGui.InsertNotification({ Type = "Success", Title = "Loaded", Content = "Press RightShift to open the menu" })

ImGui.OnFrame(function()
	-- your windows...
	ImGui.RenderNotifications() -- once per frame, after the windows
end)
```

A window that sends each kind of toast, and an Undo button: [`examples/notifications.luau`](../blob/main/examples/notifications.luau).

## Functions

| Function | |
|---|---|
| `ImGui.InsertNotification(toast)` | Queues a toast (fields below) |
| `ImGui.InsertNotification(type, content)` | The short form: `ImGui.InsertNotification("Warning", "Ping is high")` |
| `ImGui.RenderNotifications()` | Draws the toasts and runs the functions of pressed buttons. Call it once per frame |
| `ImGui.RemoveNotification(index)` | `0` is the oldest toast |
| `ImGui.ClearNotifications()`, `ImGui.GetNotificationCount()` | |
| `ImGui.ToastType` | `None`, `Success`, `Warning`, `Error`, `Info` |

| Toast field | Default | |
|---|---|---|
| `Type` | `"None"` | `"Success"`, `"Warning"`, `"Error"`, `"Info"` or an `ImGui.ToastType` value; sets the color and the default title |
| `Title` | the type's name | |
| `Content` | `""` | |
| `DismissTime` | `3000` | Milliseconds before the toast fades out |
| `ButtonLabel`, `OnButtonPress` | none | A button in the toast, and the function run when it is clicked |

Up to 5 toasts show at once; the rest wait their turn. Each toast has a close button. Roblox fonts have no icon glyphs,
so the type icons are plain characters (`+`, `!`, `x`, `i`).
