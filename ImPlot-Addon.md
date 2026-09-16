# ImPlot addon

`implot.luau` adds `ImGui.ImPlot`: [ImPlot](https://github.com/epezent/implot) by Evan Pezent. It draws interactive
plots (lines, scatter, bars, shaded areas, heatmaps, histograms, pie charts) that zoom, pan and have legends and drag
tools. It works with any of the four bundles and is 4.4 MB.

## A first plot

```lua
local ImPlotAddon = loadstring(game:HttpGet("https://github.com/lithium1on/imgui-roblox/releases/latest/download/implot.luau"))()
local ImGui = loadstring(game:HttpGet("https://github.com/lithium1on/imgui-roblox/releases/latest/download/imgui.luau"))()
ImGui.Init({ Addons = ImPlotAddon })
local ImPlot = ImGui.ImPlot

local fps = {}
ImGui.OnFrame(function()
	table.insert(fps, ImGui.GetIO().Framerate)
	if #fps > 200 then
		table.remove(fps, 1)
	end
	if ImGui.Begin("Framerate") then
		if ImPlot.BeginPlot("FPS") then
			ImPlot.SetupAxes("frame", "fps", 0, ImPlot.AxisFlags.AutoFit)
			ImPlot.PlotLine("fps", fps, { LineColor = Color3.new(0.3, 0.8, 0.4), LineWeight = 2 })
			ImPlot.EndPlot()
		end
	end
	ImGui.End()
end)
```

A complete script with a scrolling graph, a draggable limit line, bars and a pie chart:
[`examples/plots.luau`](../blob/main/examples/plots.luau).

## Conventions

- Names and argument order are ImPlot's, so [implot.h](https://github.com/epezent/implot/blob/master/implot.h) and its
  demo apply. Only call `EndPlot()` (or `EndSubplots()`) when `BeginPlot` returned `true`.
- **Data** is a table of numbers. Functions with a `values` form also take `xs, ys`:
  `PlotLine("a", values)`, `PlotLine("a", values, xscale, xstart)` or `PlotLine("a", xs, ys)`.
- **Item style** is an optional last table with [ImPlotSpec](https://github.com/epezent/implot/blob/master/implot.h)
  fields: `LineColor`, `LineWeight`, `FillColor`, `FillAlpha`, `Marker`, `MarkerSize`, `MarkerLineColor`,
  `MarkerFillColor`, `Size`, `Offset` and `Flags`. An unknown field raises an error.
- **Colors** are `Color3` values, `{ r, g, b, a }` tables (0-1) or `ImGui.COL32` numbers.
- **Out parameters** come back as extra return values: `local changed, x, y = ImPlot.DragPoint(1, x, y)`.
- **Enums** have ImPlot's names without the prefix: `ImPlot.Flags`, `AxisFlags`, `SubplotFlags`, `LegendFlags`,
  `MouseTextFlags`, `DragToolFlags`, `ColormapScaleFlags`, `ItemFlags`, `LineFlags`, `ScatterFlags`, `BarsFlags`,
  `ShadedFlags`, `HeatmapFlags`, `HistogramFlags`, `PieChartFlags` and the other item flags, `Axis` (`X1`...`Y3`),
  `Cond`, `Col`, `StyleVar`, `Scale`, `Marker`, `Colormap`, `Location` and `Bin`. `ImPlot.AUTO` is `-1`.

## Functions

### Plots and setup

| Function | |
|---|---|
| `BeginPlot(title, size?, flags?)` / `EndPlot()` | `size` is a `Vector2`; the default fills the width |
| `BeginSubplots(title, rows, cols, size, flags?)` / `EndSubplots()` | Then one `BeginPlot` per cell |
| `BeginAlignedPlots(groupId, vertical?)` / `EndAlignedPlots()` | Lines up the axes of the plots inside |
| `SetupAxes(xLabel?, yLabel?, xFlags?, yFlags?)`, `SetupAxis(axis, label?, flags?)` | Call setup functions right after `BeginPlot` |
| `SetupAxesLimits(xMin, xMax, yMin, yMax, cond?)`, `SetupAxisLimits(axis, min, max, cond?)` | `cond` defaults to `ImPlot.Cond.Once` |
| `SetupAxisFormat(axis, format)`, `SetupAxisScale(axis, scale)` | e.g. `"%.1f s"`; `ImPlot.Scale.Log10`, `Time` |
| `SetupAxisTicks(axis, values, labels?, keepDefault?)` or `SetupAxisTicks(axis, min, max, count, labels?, keepDefault?)` | |
| `SetupAxisLimitsConstraints(axis, min, max)`, `SetupAxisZoomConstraints(axis, zMin, zMax)` | |
| `SetupLegend(location, flags?)`, `SetupMouseText(location, flags?)`, `SetupFinish()` | |
| `SetNextAxesLimits(...)`, `SetNextAxisLimits(axis, min, max, cond?)`, `SetNextAxesToFit()`, `SetNextAxisToFit(axis)` | Before `BeginPlot` |

### Items

| Function | Forms |
|---|---|
| `PlotLine`, `PlotScatter`, `PlotStairs` | `(label, values, xscale?, xstart?, spec?)`, `(label, xs, ys, spec?)` |
| `PlotShaded` | `(label, values, yref?, xscale?, xstart?, spec?)`, `(label, xs, ys, yref?, spec?)`, `(label, xs, ys1, ys2, spec?)` |
| `PlotBars` | `(label, values, barSize?, shift?, spec?)`, `(label, xs, ys, barSize?, spec?)` |
| `PlotBarGroups` | `(labels, values, groupSize?, shift?, spec?)` with `values[item][group]` |
| `PlotStems` | `(label, values, ref?, scale?, start?, spec?)`, `(label, xs, ys, ref?, spec?)` |
| `PlotBubbles` | `(label, values, sizes, xscale?, xstart?, spec?)`, `(label, xs, ys, sizes, spec?)` |
| `PlotErrorBars` | `(label, xs, ys, err, spec?)`, `(label, xs, ys, neg, pos, spec?)` |
| `PlotInfLines(label, values, spec?)`, `PlotDigital(label, xs, ys, spec?)`, `PlotPolygon(label, xs, ys, spec?)` | |
| `PlotPieChart(labels, values, x, y, radius, format?, angle0?, spec?)` | `format` false hides the labels |
| `PlotHeatmap(label, rows, scaleMin?, scaleMax?, format?, boundsMin?, boundsMax?, spec?)` | `rows` is `{ { ... }, { ... } }`; a flat table takes `rows, cols` after it |
| `PlotHistogram(label, values, bins?, barScale?, range?, spec?)` | Returns the largest bin; `range` is `{ min, max }` |
| `PlotHistogram2D(label, xs, ys, xBins?, yBins?, range?, spec?)` | `range` is `{ xMin, xMax, yMin, yMax }` |
| `PlotText(text, x, y, pixelOffset?, spec?)`, `PlotDummy(label, spec?)` | |

### Tools and queries

| Function | Returns |
|---|---|
| `DragPoint(id, x, y, color?, size?, flags?)` | `changed, x, y, clicked, hovered, held` |
| `DragLineX(id, x, color?, thickness?, flags?)`, `DragLineY(id, y, ...)` | `changed, value, clicked, hovered, held` |
| `DragRect(id, x1, y1, x2, y2, color?, flags?)` | `changed, x1, y1, x2, y2, clicked, hovered, held` |
| `Annotation(x, y, color, pixelOffset, clamp, text?)`, `TagX(x, color, text?)`, `TagY(y, color, text?)` | Without text, the value is shown |
| `GetPlotLimits(xAxis?, yAxis?)`, `GetPlotSelection(...)` | `xMin, xMax, yMin, yMax` |
| `GetPlotMousePos(xAxis?, yAxis?)`, `PixelsToPlot(pixels or x, y, ...)` | `x, y` in plot units |
| `PlotToPixels(x, y, ...)`, `GetPlotPos()`, `GetPlotSize()` | a `Vector2` |
| `IsPlotHovered()`, `IsAxisHovered(axis)`, `IsSubplotsHovered()`, `IsPlotSelected()`, `CancelPlotSelection()` | |
| `SetAxis(axis)`, `SetAxes(xAxis, yAxis)`, `HideNextItem(hidden?, cond?)` | |
| `BeginLegendPopup(label, mouseButton?)` / `EndLegendPopup()`, `IsLegendEntryHovered(label)` | |
| `GetPlotDrawList()`, `PushPlotClipRect(expand?)`, `PopPlotClipRect()` | A draw list handle for custom drawing |

### Style and colormaps

| Function | |
|---|---|
| `StyleColorsAuto()`, `StyleColorsDark()`, `StyleColorsLight()`, `StyleColorsClassic()` | |
| `PushStyleColor(ImPlot.Col.X, color)`, `PopStyleColor(count?)` | |
| `PushStyleVar(ImPlot.StyleVar.X, number or Vector2)`, `PopStyleVar(count?)` | |
| `PushColormap(index or name)`, `PopColormap(count?)`, `AddColormap(name, colors, qualitative?)` | `AddColormap` returns the new index |
| `GetColormapCount()`, `GetColormapName(index)`, `GetColormapIndex(name)`, `GetColormapSize(colormap?)` | |
| `GetColormapColor(index, colormap?)`, `SampleColormap(t, colormap?)`, `NextColormapColor()`, `GetLastItemColor()` | `{ r, g, b, a }` |
| `ColormapScale(label, min, max, size?, format?, flags?, colormap?)` | |
| `ColormapSlider(label, t, format?, colormap?)`, `ColormapButton(label, size?, colormap?)` | `changed, t, color` / `pressed` |
| `GetStyleColorName(index)`, `GetMarkerName(index)`, `NextMarker()`, `ItemIcon(color)`, `ColormapIcon(colormap)`, `BustColorCache(title?)` | |
| `MapInputDefault()`, `MapInputReverse()` | Mouse and key bindings |
| `ShowStyleSelector(label)`, `ShowColormapSelector(label)`, `ShowInputMapSelector(label)`, `ShowStyleEditor()`, `ShowUserGuide()`, `ShowMetricsWindow()` | |

## Not available

- Getter-based `Plot...G` functions, custom tick formatters and axis transforms (they are C callbacks).
- `PlotImage`, drag and drop, `ShowDemoWindow` and direct `ImPlotStyle` fields (use `PushStyleVar` and `PushStyleColor`).
- Time axes show UTC: scripts have no time zone.
