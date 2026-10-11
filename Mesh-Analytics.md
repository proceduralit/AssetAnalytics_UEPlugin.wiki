# Mesh Analytics

## Overview

Mesh Analytics is an Unreal Editor tool for inspecting Static Mesh and Skeletal Mesh assets across selected Content Browser folders. It gathers useful optimization data, saves the results as a CSV file, and opens an interactive report in your default browser.

The report can help you find assets with high triangle counts, missing or excessive LODs, expensive collision, large physics data, too many material slots, oversized textures, or unusual dimensions. You can filter the results, compare any two numeric metrics on a scatter plot, and select a plotted asset in the Unreal Editor Content Browser.

![](https://raw.githubusercontent.com/proceduralit/AssetAnalytics_UEPlugin/main/Wiki/MeshAnalytics.jpg)

## Quick Start

1. In Unreal Editor, open **Edit > Editor Preferences**.
2. Select **Plugins > Asset Analytics**.
3. Add one or more project content folders to **Search Folders**.
   
   | :warning: WARNING           |
   |:----------------------------|
   | Unreal Editor cannot always unload assets reliably after analysis. To limit memory usage, analyse smaller folders and avoid processing too many memory-heavy assets in one report when options marked **Needs Asset Loading** are enabled.     |

   ![](https://raw.githubusercontent.com/proceduralit/AssetAnalytics_UEPlugin/main/Wiki/MeshAnalytics_SettingsFolders.jpg)

4. Set **Assets Per Tick** to control how many mesh assets are processed before newly loaded assets and their dependencies are unloaded. Lower values reduce peak memory usage, while higher values can finish the report faster. The default is **50**.
5. Choose whether to include Static Meshes, Skeletal Meshes, or both, and enable the columns you want to collect.

   ![](https://raw.githubusercontent.com/proceduralit/AssetAnalytics_UEPlugin/main/Wiki/MeshAnalytics_Settings.jpg)

6. Open the report command for your Unreal Engine version:
   - **Unreal Engine 4.27:** **Window > Asset Analytics > Generate Mesh Analytics Report**
   - **Unreal Engine 5.x:** **Tools > Audit > Generate Mesh Analytics Report**
7. Wait for the progress notification to finish. You can cancel the scan from the notification if necessary.
8. The completed interactive report opens automatically in your default browser.

The generated CSV and standalone HTML report are also available at:
   - **[Project]/Saved/AssetAnalytics/MeshAnalytics.csv**
   - **[AssetAnalytics Plugin]/Report/index.html**

To open a generated report manually, open `index.html` in a modern browser and drag `MeshAnalytics.csv` onto the page. You can also use **Choose CSV** to select the file.


## Using the Interactive Report

### Filtering Assets

The report starts with one inactive filter condition. Select a column, choose or enter a value, and use **Add condition** to combine additional rules. Remove a condition with its delete button.

- Numeric columns support **Less than**, **Equal to**, and **Greater than** comparisons. A blank value leaves the condition inactive.
- True/False columns provide an **Any**, **True**, or **False** selector.
- Text columns list the distinct values found in the CSV and the number of matching rows. You can select more than one value or clear the selection to make the condition inactive.

![](https://raw.githubusercontent.com/proceduralit/AssetAnalytics_UEPlugin/main/Wiki/MeshAnalytics_Filters.gif)

The status below the chart shows how many points are plotted, how many rows were filtered out.

![](https://raw.githubusercontent.com/proceduralit/AssetAnalytics_UEPlugin/main/Wiki/MeshAnalytics_FilteredPoints.jpg)

### Comparing Metrics

Use the **X-Axis** and **Y-Axis** menus to choose the two numeric or True/False columns you want to compare. Each visible point represents one mesh. Hover over a point to see its asset name, package path, asset type, and axis values.

![](https://raw.githubusercontent.com/proceduralit/AssetAnalytics_UEPlugin/main/Wiki/MeshAnalytics_XYAxes.gif)

The chart supports panning, mouse-wheel zooming, and Plotly's toolbar controls. Select **Box Zoom** and drag a rectangle to zoom into an area; the chart automatically returns to pan mode after the zoom. Use **Home** in the chart toolbar to restore the full view.

![](https://raw.githubusercontent.com/proceduralit/AssetAnalytics_UEPlugin/main/Wiki/MeshAnalytics_Zoom.gif)

### Locating Assets in Unreal Editor

Click a graph point to select it, then choose **Show in Content Browser**. The local report bridge asks the running editor to locate and select that asset in the Content Browser.

![](https://raw.githubusercontent.com/proceduralit/AssetAnalytics_UEPlugin/main/Wiki/MeshAnalytics_LocateInUE.gif)

## Performance Considerations

Mesh Analytics uses cached Asset Registry data whenever possible. Registry-only columns are generally faster because their values can be gathered without loading every mesh asset.

Parameters that require asset loading are identified in the Asset Analytics settings, including parameters that require loading only for Skeletal Meshes.

Scanning large folders or enabling several asset-loading columns increases both processing time and temporary memory use. Assets are processed in batches of ten to keep the editor responsive. Packages loaded specifically for the report are unloaded after each batch and when the report is cancelled.

For a quick first pass, enable only registry-backed columns. Run a more detailed report with asset-loading columns after filters or folder selection have narrowed the scope.

## Troubleshooting

| Problem | Suggested checks |
| --- | --- |
| An expected mesh is missing | Confirm that the mesh is inside a selected folder and that its asset type is enabled. If reference filtering is active, check whether it is unreferenced or referenced only from `/Game/Developers`. Runtime-only references may not appear in the Asset Registry. |
| The CSV cannot be saved | Confirm that the project's `Saved` directory is writable and that `MeshAnalytics.csv` is not locked by another application. Close spreadsheet software that may have the file open, then generate the report again. |
| The browser report does not open | Check the editor notification for a CSV write failure. Confirm that a default browser is configured and that local connections to `127.0.0.1:19842` are not blocked. The generated CSV should still be available in `Saved/AssetAnalytics` if gathering completed successfully. |
| **Show in Content Browser** does not work | Keep the same Unreal project open with the plugin loaded. Confirm that the asset still exists at the package path shown by the report and that local port `19842` is available. A report opened without the editor can still display data but cannot control the Content Browser. |
| Report generation is slow | Reduce the number of **Search Folders**, disable unnecessary asset-loading columns, or scan Static Meshes and Skeletal Meshes separately. Texture and collision analysis are typically more expensive than registry-only metrics. |
