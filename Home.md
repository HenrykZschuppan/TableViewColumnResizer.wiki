# TableViewColumnResizer - Detailed Usage and Internals

This page provides more detailed information about the `TableViewColumnResizer` utility. For a quick start and basic usage, please refer to the main [README.md](README.md) file in the repository.

## Purpose

This utility addresses the limitations of standard JavaFX `TableView` column resize policies (`CONSTRAINED_RESIZE_POLICY` and `UNCONSTRAINED_RESIZE_POLICY`). It aims to:

1.  **Fill available width:** Automatically resize visible columns proportionally to use the entire available horizontal space in the `TableView`.
2.  **Respect Constraints:** Honor the `minWidth` and `maxWidth` set on individual columns.
3.  **Handle Scrollbar:** Correctly subtract the width of the vertical scrollbar *when it is visible* from the available space.
4.  **Allow Overflow:** Permit a horizontal scrollbar to appear naturally if the sum of minimum column widths exceeds the calculated available space (requires `UNCONSTRAINED_RESIZE_POLICY`).

## Prerequisites

*   **JavaFX:** Developed and tested with JavaFX 21 (likely compatible with other recent versions).
*   **Column Resize Policy:** The `TableView` **must** use `TableView.UNCONSTRAINED_RESIZE_POLICY`. The static `install` method sets this automatically for convenience.

## Installation and Usage

The primary way to use the resizer is via the static `install` method:

`java`
`import framework.tableview.TableViewColumnResizer; // Adjust import if necessary`  
`import javafx.scene.control.TableView;`  

`// --- In your initialization code ---`  
`TableView<MyDataType> tableView = /* ... your TableView instance ... */;`  
`// ... configure your TableView and columns ...`  

`// Install the automatic resizing behavior`  
`TableViewColumnResizer.install(tableView);`  

`// Optionally store the instance if you need access to forceResizeColumns()`  
`// TableViewColumnResizer<MyDataType> resizerInstance = TableViewColumnResizer.install(tableView);`  
`// if (resizerInstance != null) {`  
`//     // Example: Force a resize after manually adding many items`  
`//     // Platform.runLater(resizerInstance::forceResizeColumns);`  
`// }`  


The resizer manages its listeners automatically based on the TableView's presence in the scene graph.

## How it Works Internally

The resizer achieves its goal through a combination of event listening and calculation:

1.  **Event Listeners:** It actively listens for changes that affect column layout:
    *   `TableView`'s `widthProperty`: Recalculates column widths when the table width changes (debounced for performance).
    *   `TableView`'s `visibleLeafColumns`: Recalculates immediately if columns are added, removed, or their visibility changes.
    *   `ScrollBar`'s `visibleProperty`: Recalculates immediately when the vertical scrollbar appears or disappears.
    *   `ScrollBar`'s `widthProperty`: Recalculates immediately if the scrollbar's actual width changes.
    *   `TableView`'s `sceneProperty`: Attaches/detaches all listeners to prevent memory leaks when the TableView is added/removed from the UI.

2.  **Scrollbar Detection:** It attempts to find the vertical `ScrollBar` node within the `TableView` skin using `lookupAll`. This happens initially and potentially again if not found immediately.

3.  **Available Width Calculation:** The core calculation determines the space available *for columns*:
    `AvailableWidth = TableViewWidth - HorizontalPadding - EffectiveScrollbarWidth`
    *   `HorizontalPadding` includes `Insets` plus the `HORIZONTAL_PADDING_BUFFER` (default `4.0`) constant to compensate for internal spacing.
    *   `EffectiveScrollbarWidth` is determined by checking if the found `ScrollBar` instance is currently `isVisible`. If yes, it prefers the actual `getWidth()`, falls back to `getPrefWidth()`, and finally uses `DEFAULT_SCROLLBAR_WIDTH_FALLBACK` (default `15.0`) if both are invalid.

4.  **Width Distribution:** The `availableWidth` is distributed among the `visibleLeafColumns`:
    *   **Expansion (> PrefWidth):** Extra space is distributed proportionally based on each column's "grow potential" (`maxWidth - prefWidth`). Columns with `maxWidth = Double.MAX_VALUE` receive a share based on their current preferred width relative to other infinite-width columns. Remaining space after clamping is redistributed if possible.
    *   **Shrinking (< PrefWidth, >= MinWidth):** The needed deficit is removed proportionally based on each column's "shrink potential" (`prefWidth - minWidth`).
    *   **Minimum Width (< MinWidth):** If space is insufficient even for minimum widths, columns are set to their `minWidth` (requires `UNCONSTRAINED_RESIZE_POLICY` on the TableView to allow the horizontal scrollbar).
    *   **Exact Fit:** If space matches `totalPrefWidth`, current preferred widths are used (clamped).

5.  **Applying Widths:** The calculated widths are applied by setting the `prefWidth` property of each column. Changes are only applied if they exceed a small threshold (0.5px) to minimize unnecessary layout passes.

6.  **Lifecycle Management:** It automatically attaches/detaches its listeners when the `TableView` is added to/removed from a scene to prevent memory leaks.

**Note on Initial Scrollbar Detection:** The calculation accurately accounts for the vertical scrollbar. However, the visibility and final width of the scrollbar are determined by the JavaFX layout system based on the `TableView`'s content and available height. Since the `TableView` is often populated with data *after* the initial scene display, the scrollbar might not be visible or have its final dimensions immediately when the resizer performs its first checks.

This resizer addresses this by using internal listeners (`visibleProperty`, `widthProperty`) attached to the scrollbar. These listeners ensure that the column widths are correctly recalculated **as soon as** the layout system updates the scrollbar's state after the table is populated or resized. While this process relies on the standard layout and event timing, the listener-based approach ensures the layout eventually reflects the correct scrollbar state for accurate column sizing.

## Configuration Constant

*   **`HORIZONTAL_PADDING_BUFFER` (static final double):** Default value is `4.0`. Located inside the `TableViewColumnResizer.java` source code. This buffer compensates for internal `TableView` borders or spacing not covered by `getInsets()`. If you experience a persistent, unwanted horizontal scrollbar appearing due to minimal overflow, you might need to slightly *increase* this value in the source code. Conversely, if there's consistently a tiny gap on the right, you could try *decreasing* it slightly.

## Logging

*   The class uses **SLF4j** for logging internal operations.
*   Logging can be globally toggled using the static boolean `TableViewColumnResizer.isLoggingEnabled` (defaults to `true`).
*   Output depends on both `isLoggingEnabled` being `true` AND the appropriate log level (DEBUG, INFO, WARN, ERROR) being enabled in your runtime SLF4j configuration (binding).
*   Requires `slf4j-api.jar` and a suitable binding (e.g., `slf4j-simple.jar`, `logback-classic.jar`) on the classpath at runtime to see output.

## `forceResizeColumns()` Method

*   The public instance method `forceResizeColumns()` allows triggering the internal resize calculation manually.
*   **Usage is generally not necessary** because the internal listeners handle most scenarios automatically.
*   It might be considered in complex edge cases, e.g., after extensive programmatic changes to table data *and* column visibility/properties within a single operation where you want to ensure the layout is updated immediately afterwards (potentially wrapped in `Platform.runLater`).

## Limitations

*   **`TableView` Only:** Currently designed only for `javafx.scene.control.TableView`, not `TreeTableView`.
*   **Leaf Columns:** Resizing applies to the bottom-most visible columns (`getVisibleLeafColumns`).

## Troubleshooting

*   **Columns don't fill width / Unwanted H-Scrollbar:**
    *   Verify `TableView` policy is `UNCONSTRAINED_RESIZE_POLICY` (the `install` method *should* set this).
    *   Check the value of `HORIZONTAL_PADDING_BUFFER` in the source; it might need slight adjustment for your specific CSS/theme.
    *   Enable DEBUG logging and check the calculated `AvailableWidth`, `EffectiveScrollbarWidth`, and applied column widths.
*   **No Logging Output:**
    *   Ensure `TableViewColumnResizer.isLoggingEnabled` is `true`.
    *   Verify you have `slf4j-api.jar` AND an SLF4j binding JAR (like `slf4j-simple.jar`) in your project's classpath.
    *   Check the configuration of your SLF4j binding to ensure the desired log levels (e.g., DEBUG) are enabled for the logger (e.g., `izon.framework.tableview.TableViewColumnResizer`).

## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for the full license text.

Copyright (c) 2025 Henryk Daniel Zschuppan, Mecklenburg-Vorpommern, Germany

## Contributing / Issues

Please report any bugs or suggest features via the [GitHub Issues](https://github.com/HenrykZschuppan/TableViewColumnResizer/issues) page for this repository.