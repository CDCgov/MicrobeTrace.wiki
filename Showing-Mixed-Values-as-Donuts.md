> **⚠️ Feature in development:** This feature is in development and is not yet available on the [main MicrobeTrace site](https://microbetrace.cdc.gov/).

Mixed-value node coloring makes it possible to distinguish a node containing one categorical value from a node containing several values. A mixed genotype or other mixed categorical value is displayed as a hollow, segmented ring instead of a pie chart.

The unweighted approach is the starting point: enter labels such as `2a/3a` to create equal ring segments that show which values are present.

When relative proportions are known, use the weighted approach: enter a weight after every label, such as `2a:70/3a:30`, to size the ring segments proportionally.

Although this page uses genotypes as examples, the feature can be used with any node field containing mixed categorical values.

## Visual guide

| Data represented | Appearance | Meaning |
| --- | --- | --- |
| One node with one value | Solid node | One value is associated with one person, sample, or record. |
| One node with multiple unweighted values | Hollow, multi-color ring with equal segments | Multiple values are associated with one person, sample, or record. |
| One node with multiple weighted values | Hollow, multi-color ring with proportional segments | Multiple values are associated with one person, sample, or record, and the source value supplies their relative proportions. |
| Collapsed group | Filled aggregate pie or bubble with a thicker outline | Multiple nodes have been combined. Outer slices represent the number of nodes in each complete category. |
| Collapsed group containing mixed values | Aggregate pie or bubble with only the mixed portion hollow | The hollow portion represents the members with mixed values. Its ring is divided equally for unweighted values or proportionally for weighted values. |

Individual mixed nodes have a neutral white center. In collapsed groups, the inner part of a mixed slice is transparent, so the visualization background can be seen through it.

![Four mixed-value node states: solid individual, mixed individual ring, collapsed group, and collapsed group containing a mixed value](https://github.com/user-attachments/assets/ac2f40a3-44ea-4e23-90e1-3c07d9dc24a1)

## Unweighted mixed values

Start with the unweighted approach when the data identifies which values are present but does not provide their relative proportions. Your node data must contain a field that will be used to color the nodes. For example:

| ID | Genotype |
| --- | --- |
| Sample 1 | `2a` |
| Sample 2 | `3a` |
| Sample 3 | `2a/3a` |
| Sample 4 | `2a/3a/6` |

In this unweighted example:

- `Sample 1`, containing only `2a`, is displayed as a solid node.
- `Sample 2`, containing only `3a`, is displayed as a solid node.
- `Sample 3` is displayed as a hollow ring divided equally between `2a` and `3a`.
- `Sample 4` is displayed as a hollow ring divided equally among `2a`, `3a`, and `6`.

Unweighted values are presence indicators. Equal segment widths do not claim that the underlying biological quantities are equal.

MicrobeTrace recognizes mixed values separated by:

- A slash: `2a/3a`
- A comma: `2a,3a`
- A semicolon: `2a;3a`
- A plus sign: `2a+3a`
- A vertical bar: `2a|3a`
- The word “and”: `2a and 3a`

Leading and trailing spaces are ignored. Blank, null-like, and `N/A` components are not drawn as ring segments.

> If a mixed value contains a comma in a CSV file, quote the complete field, for example `"2a,3a"`. Do not use the supported separators as part of a single category name while mixed-value coloring is enabled.

## Weighted mixed values

Use the weighted approach when the source data includes relative proportions. Add a weight after every component using `<label>:<weight>`. For example:

| ID | Genotype |
| --- | --- |
| Sample 5 | `2a:70/3a:30` |
| Sample 6 | `2a:25/3a:25/6:50` |

In this weighted example:

- `Sample 5` is displayed as a hollow ring with 70% assigned to `2a` and 30% assigned to `3a`.
- `Sample 6` is displayed as a hollow ring with 25% assigned to `2a`, 25% assigned to `3a`, and 50% assigned to `6`.

Weights may be counts, decimals, or percentages. MicrobeTrace normalizes them automatically, so these values produce the same 70-to-30 ring:

```text
2a:7/3a:3
2a:0.7/3a:0.3
2a:70%/3a:30%
```

The weights do not need to add up to 1 or 100. Every component in a weighted mix must have a finite weight greater than zero.

If the same component appears more than once, MicrobeTrace adds its weights before normalizing. For example, `A:2/A:1/B:1` becomes 75% A and 25% B.

If a weighted value is incomplete or invalid, MicrobeTrace safely displays that value with equal proportions. The warning beneath **Mixed Values** reports how many currently visible values used this fallback. Examples that fall back include:

- `A:3/B` because one component has no weight
- `A:0/B:1` because zero is not a positive weight
- `A:-1/B:2` because negative weights are not allowed
- `A:many/B:2` because the weight is not numeric

Existing unweighted values such as `A/B` remain valid and continue to use equal proportions.

## Enable mixed-value coloring

1. Load the node data and launch a visualization.
2. Open **Settings**.
3. Open the **Styling** tab.
4. Under **Color Nodes By**, select the field containing the values, such as `Genotype`.
5. Under **Mixed Values**, select **Show mixed values as hollow, multi-color rings**.
6. Close the settings panel.

The **Mixed Values** option appears only after a field has been selected under **Color Nodes By**.

If the option is not selected, a value such as `2a/3a` or `2a:70/3a:30` is treated as one ordinary category and displayed as a solid node.

![MicrobeTrace Styling settings with Color Nodes By set to Genotype and Mixed Values selected](https://github.com/user-attachments/assets/fc65f129-f0e0-4f3d-9bb1-a8fc9980c8d6)

## How mixed rings are calculated

Every distinct component receives its normal category color and transparency. Only the component label controls those style assignments. When weights are present, changing a weight changes the segment size, not its color.

### Unweighted calculation

- `A/B` creates two equal segments.
- `A/B/C` creates three equal segments.
- `A/A` contains only one distinct component and therefore remains solid.

Unweighted segments identify the distinct values that are present. They do not represent measured abundance, probability, allele frequency, or another quantitative proportion.

### Weighted calculation

- `A:3/B:1` creates a 75% A segment and a 25% B segment.
- `A:2/A:1/B:1` merges the duplicate A entries and creates the same 75-to-25 ring as `A:3/B:1`.

The final segment is closed exactly at the end of the ring so rounding does not leave a visible gap.

The colored band normally occupies the outer 50% of the node’s radius. MicrobeTrace may make small readability adjustments for narrow or irregular parts of custom shapes.

## Consistent ordering and grouping

MicrobeTrace uses a consistent component order across the legend and supported visualizations.

Values containing the same label-weight pairs in a different order are treated as the same mixed combination. Proportionally equivalent weights are also grouped. For example, `A:70/B:30`, `B:30/A:70`, and `A:7/B:3` use the same colors, segment order, and mixed legend entry.

The existing color-table order is used first. Values that are not already in that order use natural alphanumeric ordering.

Different ratios remain separate combinations. For example, `A:70/B:30` and `A:50/B:50` receive separate mixed legend rows.

## Change colors and transparency

The Node Color Table contains entries for solid values and mixed combinations.

A mixed entry uses one rectangular, striped swatch. Each stripe corresponds to one component and its width matches that component’s normalized weight. The row label displays the percentages, for example `2a 70% / 3a 30%`, and the row count is the number of nodes sharing that normalized ratio.

To change its appearance:

1. Show the **Node Color Table**.
2. Find the mixed ratio, such as `2a 70% / 3a 30%`.
3. Select a stripe in its rectangular color swatch to change that component’s color.
4. Use the transparency control beside the swatch to adjust individual component transparency.

Changing a component color or transparency updates that component wherever it appears, including:

- Solid nodes with that value
- Other mixed-value rings containing that component
- Mixed portions of collapsed nodes
- Other supported visualization views

The count for a mixed row is the number of nodes containing that mixed combination and ratio. Mixed nodes are not counted fractionally in the standalone component rows.

For example, a single `A:3/B:1` node contributes one count to the `A 75% / B 25%` row. It does not add 0.75 to A and 0.25 to B.

The proportional swatches and their controls include component names and percentages for assistive technology.

## Supported views

Mixed-value coloring, including weighted proportions, is displayed consistently across the principal node visualizations.

### 2D Network

Individual mixed nodes appear as hollow, segmented rings. The ring follows the node’s selected geometry, including custom shapes.

Collapsed groups appear as aggregate pies with a thicker outer border. Thin black lines separate the aggregate slices.

### Bubble View

Individual mixed nodes use the same hollow ring treatment as the 2D Network.

When nodes are collapsed within a Bubble group, the resulting aggregate bubble uses node-count-based outer slices, a thicker outer border, and thin black separators. Vector exports preserve the weighted ring segments.

### Map View

Individual map markers display the mixed-value ring using the node’s selected shape. Zooming the geographic map does not change the meaning, order, or proportions of its segments.

Map clustering continues to use the existing Map View cluster behavior rather than the collapsed aggregate pies used in 2D and Bubble views.

### Phylogenetic View

Mixed leaf nodes have a white center surrounded by proportionally divided colored ring segments. The component colors, ordering, and weights match the other views.

## Custom and irregular node shapes

Mixed-value coloring preserves the selected node shape. It does not replace custom geometry with a circle.

This includes regular and irregular shapes such as:

- Triangles and polygons
- Man and woman icons
- Parasites
- Viruses
- Mosquitoes
- Ticks
- Other custom node geometries

The segmented outer region follows the silhouette of the shape. MicrobeTrace adapts the hollow center to the available interior space so that narrow, concave, or disconnected portions remain recognizable.

At very small rendered sizes, the center may be enlarged slightly to keep the hollow cue visible. The outer colors remain clipped to the original shape.

## Mixed values in collapsed groups

Collapsed nodes use a different visual treatment because they represent multiple people, samples, or records.

The aggregate pie’s outer slices represent the number of members belonging to each complete category. A mixed member occupies the same outer share as any other member. Using weights changes only the divisions within that member’s hollow ring; it does not change the member’s share of the collapsed group.

### Unweighted collapsed example

Start with a collapsed group containing one unweighted mixed member:

| Member | Value |
| --- | --- |
| Person 1 | `A` |
| Person 2 | `B` |
| Person 3 | `C/D` |

The collapsed group contains three equal outer slices:

- One-third is solid in the color assigned to A.
- One-third is solid in the color assigned to B.
- One-third has a transparent inner portion and an outer ring divided equally between C and D.

![Three-member collapsed node with exactly one-third hollow and the remaining two-thirds solid](https://github.com/user-attachments/assets/8f51c031-2501-416b-a7fd-9ed8feac4968)

### Weighted collapsed example

If Person 3’s value is changed to `C:3/D:1`, the three outer slices remain equal because the group still contains three members. Only Person 3’s hollow ring changes: it is divided 75% C and 25% D.

Only the one-third associated with the mixed member is hollow. The other two-thirds remain solid.

If several members have the same normalized mixture, their combined outer slice grows according to the number of members. Unweighted mixtures remain evenly divided, while weighted mixtures retain their normalized proportions within that slice.

Collapsed groups also include:

- A visibly thicker outer border identifying the node as an aggregate
- Thin black lines between top-level pie slices
- No black inner outline around the hollow portion

Because the hollow part of a collapsed slice is transparent, it may appear white when the visualization or exported image has a white background.

## Reading the legend

The legend deliberately uses rectangular swatches rather than miniature node shapes.

For an unweighted value such as `A/B`, the swatch has two equal stripes and the row is labeled `A 50% / B 50%`. For a weighted value such as `A:3/B:1`, the swatch uses 75% of its width for A and 25% for B, and the row is labeled `A 75% / B 25%`.

- Solid values use the standard single-color swatch.
- Mixed combinations use one rectangular swatch divided into colored stripes.
- Stripe widths match the normalized component weights.
- Labels show each component’s percentage.
- The stripe order matches the order used in the nodes.
- Equivalent reordered or proportionally scaled values share one row and count.
- The legend does not use hollow rings or donuts.

This keeps the legend consistent with the other color-table entries while still showing every component and proportion in a mixed value.

## Saving and exporting

Saving the project as a `.microbetrace` session preserves the mixed-value setting, source node values, component colors, and component transparency values. No new setting or session format is required for weighted values.

Existing sessions, unweighted mixed values, and color assignments remain compatible. Legacy mixed values continue to use equal proportions.

Normal visualization exports capture the displayed mixed-value styling, including both equal unweighted segments and proportional weighted segments. Remember that transparent portions of collapsed nodes may appear white in raster exports or other formats that use a white background.

## Interpretation guidance

Use the visual shapes as follows:

- **Solid** means one value in one individual node.
- **Hollow and evenly segmented** means several unweighted values in one individual node.
- **Hollow and proportionally segmented** means several values with explicit relative weights in one individual node.
- **Filled and proportionally divided with a thick border** means several nodes have been collapsed; the outer slices are based on node counts.
- **Partly hollow aggregate** means that only some members of a collapsed group contain mixed values.

Only interpret segment widths as proportions when the source value includes valid weights. Equal segments in a legacy value such as `A/B` indicate that no explicit weighting was supplied.

## Helpful notes

- Each node is counted once, even when its value contains multiple components.
- Each distinct normalized mixed combination or ratio receives its own legend row.
- Equivalent unweighted values such as `A/B` and `B/A` are combined.
- Equivalent weighted values such as `A:70/B:30`, `B:30/A:70`, and `A:7/B:3` are combined.
- Duplicate component labels are merged by adding their weights.
- Component colors and transparency remain consistent between individual and collapsed nodes.
- Solid and mixed nodes may use the same underlying component colors; the fill treatment distinguishes their meanings.
- The selected node geometry is preserved.
- The setting is off by default, preserving the previous behavior for existing sessions and datasets.
- The invalid-weight warning is recalculated when the selected color field, visible data, or **Mixed Values** setting changes.

## Quick troubleshooting

- **The Mixed Values option is missing:** Select a field under **Color Nodes By**. The option is hidden when node coloring is set to **None**.
- **A mixed value still appears solid:** Confirm that the option is selected and that the value contains at least two distinct, nonblank components separated by a supported delimiter.
- **A weighted mix is shown with equal segments:** Check the warning beneath **Mixed Values**. Every component needs a finite, positive weight; partial, zero, negative, or nonnumeric weights cause that complete value to fall back to equal proportions.
- **The warning count changed after filtering:** This is expected. It reports invalid weighted values in the currently visible data.
- **A comma-separated mix does not import correctly from CSV:** Put quotation marks around the complete field, for example `"A:3,B:1"`.
- **A value is being split unexpectedly:** Check whether its category label contains `/`, `,`, `;`, `+`, `|`, or the word “and.”
- **The colors are unexpected:** Open the Node Color Table and edit the stripes in the mixed-value swatch. Also check for inconsistent spelling or capitalization in the source data.
- **The component order differs from the source text:** This is expected. MicrobeTrace uses a canonical order so equivalent mixtures look the same in every view.
- **Two mixes have separate legend rows:** Check their normalized ratios. The same labels with different proportions are intentionally treated as different mixed combinations.
- **Only part of a collapsed node is hollow:** This is intentional. Only the node-count share belonging to mixed members is hollow.
- **An individual node has a white center instead of a transparent center:** Individual mixed nodes intentionally use a neutral white center. Transparency is used for the hollow portion of collapsed aggregate slices.
- **A transparent aggregate hole looks white:** The view or exported image may have a white background. Change the visualization background to confirm that the hole is transparent.
- **The hollow center or a small weighted segment is hard to see:** Zoom in or increase the node size. At extremely small on-screen sizes, there may not be enough pixels to display every segment clearly.

## Current limitations

- MicrobeTrace does not infer a mixture or weights from multiple unrelated columns. The components and optional weights must appear together in the selected node-color field.
- Weighted components must use finite, positive numbers. Invalid or incomplete weighted mixes fall back to equal proportions.
- Separator characters cannot be used literally within a single category name while mixed-value coloring is enabled.
- At extreme zoom levels, very small nodes or very small weighted segments may not have enough screen pixels to show every color or hollow region clearly.
