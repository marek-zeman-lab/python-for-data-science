# Implementation Plan: Interactive California Housing Explorer

## Problem and approach

Extend `assignment7.ipynb` with a live Matplotlib map for the California housing dataset. The implementation will keep all calculations in the homework calculation cell and all interactive UI behavior in the homework interface cell. The existing `draw_california(ax)` helper will remain the source of the real Census boundary and clipping patch.

## 1. Establish and preserve the notebook state

- Work only in the existing homework cells and the required `outputs/` artifacts.
- Do not alter the data-loading cell, existing demo cells, or `draw_california`.
- Preserve the existing notebook structure and rerun definitions before the launch cell.
- Keep all numerical helpers alongside `summarize_cells` in the "HOMEWORK CALCULATIONS" cell.
- Keep callbacks, controls, artists, and return-object state in `launch_explorer`.
- Leave the input `DataFrame` unchanged and avoid mutating it in any callback.

## 2. Implement `summarize_cells`

- Define constants for:
  - grid origin `(-125, 32)`;
  - longitude limit `-114`;
  - latitude limit `42.5`;
  - default cell size `0.25`.
- Validate the cell size and range inputs with clear `ValueError` behavior. The ranges will be sequences of `(minimum, maximum)`, with reversed or outside-grid values handled predictably rather than producing silent mismatches.
- Copy or select the source frame without assigning or sorting the original.
- Apply HouseAge and MedInc filters independently:
  - inclusive lower and upper endpoints;
  - AND between the two filters;
  - default `None` means no filter or the full dataset range.
- Assign observations to fixed grid indices using:
  - `ix = floor((Longitude - (-125)) / cell_size)`;
  - `iy = floor((Latitude - 32) / cell_size)`.
- Exclude observations outside `[-125,-114) × [32,42.5)` or beyond the upper edge.
- Return only nonempty cells and aggregate by `(ix, iy)`:
  - `n`: observation count;
  - `median_usd`: median of `MedHouseVal * 100000`.
- Return columns exactly `["ix", "iy", "n", "median_usd"]`, including for an empty selection, and use integer/appropriate numeric dtypes consistently.
- Independently test:
  - unchanged input;
  - default ranges;
  - inclusive range endpoints;
  - AND filtering;
  - lower and upper grid-edge handling;
  - no matching observations;
  - custom cell size if supported.

## 3. Add fixed full-dataset color scaling

- Inside `launch_explorer`, calculate the fixed color limits once from the complete dataset:
  - `vmin = frame["MedHouseVal"].min() * 100000`;
  - `vmax = frame["MedHouseVal"].max() * 100000`.
- Use those limits for every map update and every filter state.
- Do not recompute the limits from filtered observations.
- Leave empty cells uncolored by representing only nonempty cell rectangles or by masking a dense grid with NaN values.
- Label the colorbar clearly in USD.

## 4. Build the interactive Matplotlib layout

- Switch to or use the existing live `"widget"` Matplotlib backend.
- Create one figure with:
  - a map axes;
  - a HouseAge `RangeSlider`;
  - a MedInc `RangeSlider`;
  - a Reset `Button`;
  - one status/details text region or nearby text elements.
- Default slider ranges exactly cover the full minimum and maximum values for their respective columns.
- Label MedInc as dataset units, not dollars.
- Use `draw_california(ax)` to establish the coastline, geographic axes, ocean/land colors, border, and aspect.
- Render median values as 0.25-degree rectangles above the land.
- Clip the colored collection or artist to the returned California `land` patch so colored cells do not appear outside the state outline.
- Keep pan/zoom enabled through the normal Matplotlib toolbar rather than replacing or disabling navigation.

## 5. Wire live filtering

- Add a shared update callback for both range sliders.
- Read both current slider values, combine filters with AND, and call `summarize_cells`.
- Replace or update the existing heatmap artist rather than rebuilding the full figure.
- Reapply the fixed full-dataset `vmin/vmax`.
- Update the status with the current selected observation count.
- Handle zero selected observations without exception:
  - remove or clear all heatmap colors;
  - show a clear "no observations" status;
  - leave the California outline and fixed colorbar visible.
- On every filter change, refresh or clear stale selection details so details cannot continue showing a cell whose data changed.

## 6. Implement click details

- Connect an axes `button_press_event` callback.
- Ignore toolbar/navigation actions and clicks outside the map domain.
- If a click is within `[-125,-114) × [32,42.5)`:
  - derive `ix` and `iy` from the fixed grid origin;
  - find the matching row in the current summarized cells;
  - if present, show longitude and latitude bounds plus observation count and median in dollars;
  - if absent, show a clear empty-cell message with the grid bounds.
- If clicked outside the fixed grid domain, show an explicit outside-grid message.
- Keep pan/zoom behavior; do not treat every navigation drag as a cell selection.
- Recompute details from the currently filtered summary rather than storing stale median data.

## 7. Implement Reset

- Set both range sliders to their full observed ranges.
- Reset the axes view to the fixed full California view:
  - `(-125, -114)` longitude;
  - `(32, 42.5)` latitude.
- Clear the selection/details text.
- Trigger the same shared update callback so the status and heatmap return to the full dataset state.
- Do not rebuild the figure unless necessary.

## 8. Create a robust return object

- `launch_explorer` will return a small object or namespace containing callback-essential references, such as:
  - figure and axes;
  - controls;
  - heatmap artist;
  - status/details artists;
  - fixed limits;
  - the active summarized cells;
  - last selection state.
- This keeps callbacks alive and makes notebook verification and snapshot capture straightforward.

## 9. Verify the calculation layer

- Run targeted checks directly in notebook or Python code:
  - default summary matches `len(frame)` in the `n` column total;
  - filtered summary totals match the AND-filtered DataFrame row count;
  - median values equal `MedHouseVal` medians for each matching grid cell;
  - cells respect lower-inclusive and upper-exclusive boundaries;
  - empty-frame/range behavior retains the required output columns;
  - input row order and values remain unchanged.

## 10. Verify and capture the interface

- Exercise the default state and confirm:
  - all California observations are represented by the default filters;
  - status count equals the full data row count;
  - fixed USD scale and colorbar are visible;
  - clicking occupied, empty, and outside-grid locations behaves correctly.
- Filter to HouseAge `20–40` and MedInc `3–6`:
  - confirm status equals the inclusive AND selection;
  - confirm all heatmap cells refresh and stale details clear;
  - save `outputs/map_filtered.png`.
- Return to the full state and save `outputs/map_default.png`.
- Test Reset from a filtered state and a cleared/empty selection.
- Confirm that pan/zoom remains usable and the map view survives normal interactions.

## 11. Deliver notebook artifacts

- Save any implementation plan to `outputs/InteractiveMapPlan.md` before implementation, preserving this initial plan.
- After implementation, append a concise section covering:
  - summary of code changes;
  - commands/checks actually performed;
  - observed pass/fail results;
  - remaining limitations or environment-dependent widget behavior.
- Restart the kernel and run all notebook cells before submission.
- Ensure PNG snapshots and the plan exist and are readable.

## Primary acceptance criteria

- The two stub cells are fully implemented.
- The calculation interface is independently checkable.
- The map uses the supplied real outline and clips colored cells to land.
- Filtering and clicks use current data and fixed full-dataset color limits.
- Empty states, reset behavior, status, pan/zoom, and snapshots all work.

## Implementation summary — actual checks

- Implemented `summarize_cells` and numerical helpers only in the `884cf8cdfcc9f61d` calculation cell.
- Implemented `launch_explorer`, Matplotlib widgets, callbacks, colorbar, clipping, status text, click details, and reset only in the `56cc4eee2c63fd54` interface cell.
- Verified the notebook JSON parses successfully and both designated code cells compile.
- Default full-dataset summary: 20,640 observations, 518 nonempty cells.
- HouseAge `20–40` and MedInc `3–6`: 5,775 observations, 250 nonempty cells.
- Empty range check: exact columns `["ix", "iy", "n", "median_usd"]`, shape `(0, 4)`, no exception.
- Confirmed the input DataFrame remained unchanged.
- Remaining limitation: widget interaction and PNG snapshot rendering require the Jupyter kernel and live Matplotlib widget backend.

## Snapshot generation — actual check

- Extracted `draw_california`, `summarize_cells`, and `launch_explorer` from `assignment7.ipynb` and ran them with Matplotlib's Agg backend.
- Saved `outputs/map_default.png` with all 20,640 observations.
- Saved `outputs/map_filtered.png` with HouseAge `20–40` and MedInc `3–6`, totaling 5,775 observations.
- Both snapshots use the fixed full-dataset USD color limits established by the explorer.

## Implementation Summary, Checks, and Limitations

- Added `summarize_cells` and numerical helpers to the `HOMEWORK CALCULATIONS` cell, including inclusive AND filtering, fixed-grid index assignment, median USD aggregation, and exact empty-result columns.
- Added `launch_explorer` to the `HOMEWORK INTERFACE` cell with RangeSliders, live heatmap updates, fixed full-dataset USD color limits, California outline clipping, click details, status text, and Reset behavior. Callback references are retained in the returned namespace and updates call `fig.canvas.draw_idle()`.
- Verification: notebook JSON parsed with 19 cells and both designated code cells compiled successfully.
- Verification: the full dataset produced 20,640 observations across 518 nonempty cells.
- Verification: HouseAge `20–40` and MedInc `3–6` produced 5,775 observations across 250 nonempty cells.
- Verification: an impossible empty range returned exactly `["ix", "iy", "n", "median_usd"]` with shape `(0, 4)` and no exception.
- Verification: `housing.equals(original)` remained `True`, confirming the input DataFrame was not mutated.
- Generated both PNGs with a non-interactive Agg backend by extracting the notebook functions; the default and filtered snapshots used the same fixed full-dataset USD scale.
- Limitation: the supplied 2024 U.S. Census California outline is a modern, coarse boundary and is not a set of historical census block-group polygons.
- Limitation: the Matplotlib aspect adjustment uses a display-only latitude approximation at 37 N; it does not represent distance or area accurately.
- Limitation: widget interaction and full Jupyter rendering depend on the live kernel and `ipympl` widget backend.
- Based on visual inspection of the rendered map, the vertical positions (heights) of the individual sliders and the summary table/text were manually adjusted to improve the layout and prevent overlapping with the colorbar.
