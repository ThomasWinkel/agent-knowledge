---
title: Visio shape area and length
description: Read when a Visio add-in measures a shape's area or line length (takeoff quantities), wonders whether the drawing scale applies, or sees noise in measured values.
---

# Visio shape area and length

Measured with Visio 2019 (build 20625), shapes drawn by COM; values in internal units (inches, square inches).

- **No scale math:** shape coordinates and cells are in drawing units. `Width`, `Shape.AreaIU`, `Shape.LengthIU` and `PATHLENGTH` give real-world sizes on a 1:1 page, a 1:50 page and after switching that page to 1:100 alike. Convert: m = in x 0.0254, m² = in² x 0.0254².
- **Area: COM only.** `Shape.AreaIU(includeSubshapes)` is exact for rotated rectangles, ellipses (pi x a x b), polygons and shapes with holes (`Selection.Combine`: outer minus inner). The ShapeSheet has no area function (`PATHAREA`: "Unknown function name"); `Width*Height` is only the bounding box.
- **Length:** `Shape.LengthIU(includeSubshapes)` sums all geometry sections; for a closed 2D shape that is the perimeter (a shape with a hole: both outlines). A dynamic connector's value follows its rerouting.
- **`PATHLENGTH(Geometry1.Path)`** covers one section only and returns a plain number in inches, not a distance: `PATHLENGTH(...)/(1 m)` shows `m^-1`; multiply by 0.0254 instead. It recalculates live (size change, connector reroute), so a User cell with it raises `CellChanged`.

- **Single precision:** `AreaIU`, `LengthIU` and `PATHLENGTH` return the exact value rounded to `float`, widened to `double`: a 1 m line gives `1.0000000076293944` m, 80 m `79.99999750976562`, a 10 x 10 m rectangle `99.99999377441415` m². Relative error measured up to 4.6e-8 (lengths 0.5 m - 10 km), 6.2e-8 (areas 6 m² - 1 km²), the same at 1:1, 1:100, 1:1000 (Visio 2019 build 20625, 2026-12-16). The coordinate cells (`BeginX`, `EndX`, `Width`) are exact to `double` (1e-16). Round measured values to 6 significant digits: 7 still keep the noise just below a power of ten (`99.99999377` -> `99.99999`); fixed decimals fail as the error is relative.

```vb
area_m2  = shp.AreaIU(True) * 0.0254 ^ 2
length_m = shp.LengthIU(True) * 0.0254
```

```csharp
// 6 significant digits: removes Visio's single-precision noise (80.00000061 -> 80).
static double RoundMeasured(double v)
{
    if (v == 0 || double.IsNaN(v) || double.IsInfinity(v)) return v;
    var decimals = 5 - (int)Math.Floor(Math.Log10(Math.Abs(v)));
    if (decimals is >= 0 and <= 15) return Math.Round(v, decimals, MidpointRounding.AwayFromZero);
    var scale = Math.Pow(10, decimals);
    return Math.Round(v * scale, MidpointRounding.AwayFromZero) / scale;
}
```

## Gotchas

- `AreaIU` is 0 for a shape without fill (`Geometry1.NoFill` TRUE), even if its outline is closed; also for lines, open polylines and connectors.
- Groups: `AreaIU(False)` and `LengthIU(False)` are 0 (no own geometry); pass `True` to include the sub-shapes. A formula referencing `Geometry1.Path` is refused on a group, and `GeometryN.Path` of a missing section is refused at write ("Referenced cell Geometry2.Path does not exist").
- An area change does not fire `CellChanged` by itself; only cells that depend on the geometry (`Width`, `Height`, a `PATHLENGTH` cell) do. To react to area changes, watch size cells, keep a dependent User cell, or watch the Geometry sections:
  - `AddAdvise(visEvtCellChanged)` with `SetFilterSRC` range `visSectionFirstComponent` (10), row 0, cell 0 to `visSectionLastComponent` (239), 32767, 32767 (one range spans all Geometry sections) fired on a resize (5 events), a line end point moved (3), a group member resized (5, the event's cell is the member's: walk `ContainingShape` up to the top-level shape), and Undo; a move fired none; a connector rerouted by a moved shape fired 5 at the connector. In-process handler with 4 COM calls (cell shape, top-level walk, page ID): ~6.6 us per event (441 events, 2.9 ms; Visio 2019 build 20625, 2026-12-15).
- `Page.DrawPolyline` with points 3 + 4 + 3 units long gave `LengthIU` 7 (one segment fewer than given; a closed point list lost its closing segment in the length, not in the area). Not checked for shapes drawn with the UI tools.
- Timing out of process (PowerShell, 500 shapes) is no guide: `AreaIU` took ~8 ms per call there, mostly add-in idle work in between; measure in process.
