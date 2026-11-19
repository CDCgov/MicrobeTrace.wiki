⚠️ **Feature in development:** The 3D Network view is currently available only in the development version of MicrobeTrace and is not yet available on the [main MicrobeTrace site](https://microbetrace.cdc.gov/).

The 3D Network view displays your network in an interactive three-dimensional scene. Use it alongside 2D Network to:

1. Inspect connections from different angles.
2. Recognize node categories using shapes, colors, labels, and sizes.
3. Save a camera view and node arrangement, or export an image with its legends.

The screenshots below show the updated development build. Your controls may differ if your development build has not yet received these changes. All examples were captured in MicrobeTrace; the small network is the built-in sample dataset.

### Use case 1: Explore a network in three dimensions

#### Before you begin

Load node and link files, sequence-based network data, or a saved MicrobeTrace session. To follow the examples, choose **Continue with Sample Dataset** on the welcome screen.

#### Steps

1. Load your data and select **Launch**, or continue with the sample dataset.
2. Open **View > 3D Network**. You can dock this pane beside other views.

<img alt="MicrobeTrace View menu showing 3D Network directly below 2D Network" src="https://raw.githubusercontent.com/wiki/CDCgov/MicrobeTrace/images/3d-network/01-open-view-20261119.png" />

3. On first opening, wait for **Preparing 3D layout…** to finish. The network appears when its initial arrangement and camera framing are ready.
4. Select **Fit Network**, the eye button, if the visible nodes need to be brought into view.
5. Leave the toolbar toggle on **Rotate** and drag the background to orbit the network. Switch it to **Pan** to move the network with a left drag. Right-drag pans in either mode; scrolling zooms.
6. Select **Freeze Layout**, the pin button, to hold node positions while exploring. The same button becomes **Resume Layout**. Freezing also lets you stop initial preparation early if needed.

<img alt="The sample network with updated 3D shapes, Rotate navigation, a frozen layout, docked legends, and camera preset buttons" src="https://raw.githubusercontent.com/wiki/CDCgov/MicrobeTrace/images/3d-network/02-overview-20261119.png" />

The lower-left count describes the currently visible nodes and links. While the network has focus, **+ / −** zoom and **F** fits the network. **Reset Camera** restores the default viewing direction and frames the nodes.

#### Choose a repeatable camera direction

The buttons around the lower-right compass provide four presets:

| Button | Viewing plane or direction |
| --- | --- |
| **XY** | X points right and Y points up. |
| **XZ** | X points right and Z points up. |
| **YZ** | Y points right and Z points up. |
| **Isometric** | Looks from positive X, Y, and Z, with Y upright. |

<img alt="Compass in the XY camera orientation, with XY above, XZ left, YZ right, and Isometric below" src="https://raw.githubusercontent.com/wiki/CDCgov/MicrobeTrace/images/3d-network/09-camera-presets-20261119.png" />

Presets change the viewing direction without moving nodes or changing the current pan target and viewing distance. Select **Fit Network** afterward if needed.

The compass follows the camera: **X is red, Y is green, and Z is blue**. Dashed arrows point away from you. An axis viewed end-on appears as a dot toward you or a ring away from you.

#### Rotate the camera automatically

Select **Play camera rotation**, the triangle button, to turn around the current camera target. A full turn takes about 30 seconds. Select it again, now showing **Pause camera rotation**, to hold the angle.

<img alt="MicrobeTrace with automatic camera rotation active and its pause button highlighted" src="https://raw.githubusercontent.com/wiki/CDCgov/MicrobeTrace/images/3d-network/05-camera-navigation-20261119.png" />

Playback works with a frozen layout. Dragging, switching Rotate/Pan, choosing a preset, fitting or resetting the camera, recalculating the layout, or hiding/closing the pane pauses playback. Saved sessions reopen with playback paused.

### Use case 2: Recognize node categories with shapes and labels

#### Before you begin

Choose a categorical node field, such as **State**, **WHO Class**, **Profession**, or **Node type** in the sample. These screenshots use **State** for both shapes and colors so all nine available shapes can be demonstrated.

#### Steps

1. Select the 3D view's settings button. On **Nodes**, expand **Shapes and Sizes**.
2. Leave **Size By** as **None** for a uniform size and increase **Size** to inspect the shapes. The example uses size **6** and **Border Width 1.2**.
3. Select **Show Shapes**. A new **3D Node Shapes** legend normally docks beside the other key tables. **Shape Table** offers **Show**, **Dock**, and **Hide**; an already visible legend keeps its saved mode.
4. Choose **State** under **3D Shape By** in the legend. Open a category's shape dropdown to change its assignment.

<img alt="The docked 3D shape legend and its picker showing sphere, cube, cone, cylinder, diamond, square pyramid, torus, capsule, and five-point star" src="https://raw.githubusercontent.com/wiki/CDCgov/MicrobeTrace/images/3d-network/03-shape-legend-20261119.png" />

5. Use **Shape Style**, **Detail**, and **Lighting** to adjust the appearance:

| Setting | Choices and effect |
| --- | --- |
| **Shape Style** | **Optimized** is the default with the updated proportions and outlines. **Earlier refined** uses the previous refinement's proportions; it is not the original coarse shape set. |
| **Detail** | **Balanced** is the default. **Adaptive to zoom** reduces detail for small, distant nodes and increases it when they are larger. **Fine** keeps higher detail and may cost more performance. |
| **Lighting** | **Fixed** is the default. **Camera fill** lets the fill light follow your viewing direction. |
| **Border Width** | Changes silhouette and structural-edge thickness. Smooth shapes avoid an internal grid; faceted shapes retain their face boundaries. Set **0** to hide outlines. |

<img alt="3D Nodes settings showing Optimized style, Balanced detail, Fixed lighting, docked shape table, uniform size, and Border Width 1.2" src="https://raw.githubusercontent.com/wiki/CDCgov/MicrobeTrace/images/3d-network/04-node-settings-20261119.png" />

6. To vary size by a numeric value, choose **Size By**, then adjust **Min Size** and **Max Size**.
7. Under **Labels and Tooltips**, choose a label field, size/orientation, and one or more tooltip fields. If labels overlap, use **None** for labels and inspect tooltips instead.
8. Under **Colors**, select **Show Colors** to open Global Settings alongside the 3D settings. Global colors apply across views.

#### Understand the shapes and legend

- The nine choices are **sphere, cube, cone, cylinder, diamond, square pyramid, torus/ring, pill/capsule, and five-point star**. Assignments repeat beyond nine categories and remain stable while filtering.
- Equal size values aim for comparable visual prominence across shapes. Perspective and viewing angle still matter: a torus loses its hole edge-on, a capsule looks round end-on, and a star is less distinctive edge-on. Orbit or use **XY** to inspect their faces.
- **Count** and optional **Frequency** describe visible nodes. **(Empty)** groups missing values.
- Edit category names or headings, sort with the column arrows, and use the table settings for counts and frequencies. Collapse the table to save space, or float it into a separate dialog. Scroll within long tables to reach every row.
- The **3D Node Shapes** legend controls 3D. The separate **Node Shapes / 2D Shapes** table controls 2D. Shape assignments, labels, tooltips, and size controls remain independent between the views.

### Use case 3: Inspect link origins and direction

#### Before you begin

Use multiple link sources to compare origins. The sample combines contact-tracing and genetic-distance links. Arrowheads require records marked as directed.

#### Steps

1. Choose **Origin** in **Link Colors**. Links supported by two origins appear in **Duo-Link**.
2. Open the 3D settings, choose **Links**, and expand **Shapes and Sizes**.
3. Set **Width**, or choose a numeric **Width By** field with minimum/maximum widths. **Reciprocal** reverses the mapping.
4. Move **Transparency right to make links more transparent**. **Use legend transparency** removes this local override and returns to the color keys' transparency settings.
5. Set **Arrows** to **Show** for directed links. Set **Bidirectional** to **Show** for reverse arrowheads on directed records also marked as bidirectional.

<img alt="3D Links settings showing Transparency, Width By, Width, disabled frozen-layout Length, and arrow controls" src="https://raw.githubusercontent.com/wiki/CDCgov/MicrobeTrace/images/3d-network/06-link-settings-20261119.png" />

Dual-origin links use a solid stroke for the first origin and dashed bands for the second, with each origin's color and transparency. Arrowheads have contrasting outlines. Link labels and tooltips are under **Labels and Tooltips**; distance formatting follows the global metric and TN93 display format.

### Work with selections, filters, and larger networks

Selecting a node selects the same record in linked views. Use **Shift**, **Ctrl** on Windows, or **Command** on macOS while clicking to adjust a selection. Click the background or press **Escape** with the network focused to clear it. **Network > Display** in 3D settings controls neighbor highlighting.

Shared distance thresholds, nearest-neighbor rules, minimum cluster size, subsets, and timeline filters change the visible network. Links appear only when both endpoints are visible.

Use 3D as a complementary visualization and keep 2D available for larger-network overviews. A **Large network in 3D** advisory appears above **750 visible nodes or 1,500 visible links**, with stronger guidance above **2,000 nodes or 4,000 links**. These are advisory thresholds, not enforced limits.

<img alt="Large network advisory for 1,000 nodes and 2,000 links, recommending filtering or freezing and offering 2D or continued 3D exploration" src="https://raw.githubusercontent.com/wiki/CDCgov/MicrobeTrace/images/3d-network/12-large-network-advisory-20261119.png" />

Start with a smaller subset through **Settings > Filtering**. Let positions settle, then **Freeze Layout**. Freezing stops layout calculations; it does not remove the cost of drawing many labels, arrows, and outlines. For richly styled networks, a more conservative starting point is about **250 nodes / 500 links**. Responsiveness depends on the computer, display, link density, and styling; filter further or reduce detail when needed.

### Save the view and reproduce a figure

#### Save a complete session

Use **File > Save** to preserve data, filters, colors, legends, 3D appearance, node positions, camera orientation, and frozen-layout state. Reopening restores the saved arrangement and camera with playback paused.

#### Export and restore layout coordinates and camera

**Recalculate Layout** produces a repeatable arrangement for the same visible graph, link length, and application version when allowed to finish. Filtering, freezing early, or resuming a previous layout can produce a different history. Save a layout snapshot to preserve a particular arrangement.

1. Freeze the layout and pause playback at the desired angle.
2. Select **Export Screen**, then expand **Layout and camera** in **Export Network Image**.
3. Select **Export layout and camera (JSON)**. The file downloads and the dialog closes.

<img alt="Export Network Image with Layout and camera expanded and the JSON download button visible" src="https://raw.githubusercontent.com/wiki/CDCgov/MicrobeTrace/images/3d-network/11-export-layout-20261119.png" />

4. To restore, load the same data and apply the same filters. Open **3D Network Settings > Network > Layout > Restore layout and camera**, then choose the JSON file.

<img alt="3D Network Settings showing a successful layout and camera restoration and the frozen-layout confirmation" src="https://raw.githubusercontent.com/wiki/CDCgov/MicrobeTrace/images/3d-network/10-restore-layout-20261119.png" />

The visible node IDs and links must match. Restoration freezes positions and pauses playback. Match the saved view dimensions for consistent figure framing. The JSON preserves coordinates, camera, and shape style/detail/lighting choices; save a full session alongside it for data, filters, colors, category assignments, and other styling.

### Export an image

1. Arrange the camera, freeze the layout, and pause playback. Display the color and 3D shape keys you want included.
2. Select **Export Screen** to open **Export Network Image**.
3. Enter a filename and select **png**, **jpeg**, or **webp** beside it.
4. Expand **Advanced** to set **Scale** from **0.1–2**, review **Resolution**, and adjust **Quality** for JPEG/WebP. PNG remains lossless.
5. Select **Export**. The dialog closes while the image is prepared. **Cancel** closes without downloading.

<img alt="Export Network Image with filename, PNG format, Advanced Scale, live Resolution, Quality, and the Export button" src="https://raw.githubusercontent.com/wiki/CDCgov/MicrobeTrace/images/3d-network/07-export-image-20261119.png" />

Displayed node/link color keys and the 3D shape legend are included automatically. Hidden keys and the 2D shape legend are excluded; there are no separate legend checkboxes in this dialog. Resolution describes the network image before keys and padding are added. Larger scale changes image dimensions; **Fine** detail must be selected separately if desired. Adaptive detail exports use Balanced geometry.

This PNG was exported directly from the example network:

<img alt="Actual MicrobeTrace PNG export containing the updated nine-shape network and its node color, link origin, and 3D shape legends" src="https://raw.githubusercontent.com/wiki/CDCgov/MicrobeTrace/images/3d-network/08-exported-network-20261119.png" />

### Quick troubleshooting

- **3D Network is missing:** It is available only in the development version.
- **The graph is off-screen:** Select **Fit Network** or **Reset Camera**.
- **No nodes match the filters:** Review global filters, selected subset, and timeline range.
- **The network keeps moving:** Freeze the layout and pause camera playback; these are separate controls.
- **The shape legend is missing:** Select **Show Shapes** under **Nodes > Shapes and Sizes**, choose **Dock** or **Show**, and expand the table if collapsed.
- **A key is missing from the image:** Display its table before exporting; choose a field under **3D Shape By** for a category shape key.
- **Arrows do not appear:** Check **Arrows > Show** and the records' direction flags. Reverse arrowheads also require the bidirectional flag and display switch.
- **Length is disabled:** Resume the layout before changing link length.
- **A layout JSON is rejected:** Restore the same visible node IDs and links, including the same filters.
- **A WebGL error appears:** Choose **Retry** or **Open 2D Network**.

Grouping surfaces, collapsed aggregate nodes, and geographic/cluster layouts remain features of 2D Network. The 3D view uses a force-directed arrangement; custom shape models, node dragging/pinning, and video export are not currently available.
