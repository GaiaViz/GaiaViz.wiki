----
# Native Table - Field Constants

- `np_node` table
  - [`type`](#node-type) - scene node types include camera, glyph, grid or link.
  - [`np_topo_id`](#node-np_topo_id) - glyph's topological space (child coordinate space).
    - Topology and Geometry are not the same and set separately!
  - [`geometry_id`](#node-np_geometry_id-primitives) - shape drawn (hard-coded primitive or 3D model).
  - [`np_palette_id`](#node-np_palette_id) - color palette used by the node.
    - [`np_color_id`](#node-np_color_id) - color index within the palette.
  - [`tag_mode`](#node-tag_mode) - (encoded) text tag display attributes: hide/show, font, size, box style.
  - Also see [Native Tables](Native-Tables#np_node) for node scene graph overview.
- `np_globals` table
  - fullscreen
  - `menu_mode`
- `np_ch-map`table


***

## Node **`type`**
| id | Node Type | Description |
| --- | --- | --- |
| 1 | camera| Camera (default scene has 4 cameras) |
| 5 | glyph | Glyph objects have geometry and topology |
| 6 | grid | Grid (either main grid or a subgrid) |
| 7 | link | Link between two nodes (glyph and/or grid), use `ratio` for thickness |


***

## Node `np_geometry_id` (primitives)
| id | Geometry Name |
| --- | --- |
| 0 | Cube wireframe |
| 1 | Cube solid |
| 2 | Sphere wireframe |
| 3 | Sphere solid |
| 4 | Conewireframe |
| 5 | Cone solid |
| 6 | Torus wireframe |
| 7 | Torus solid |
| 8 | Dodecahedron wireframe |
| 9 | Dodecahedron solid |
| 10 | Octahedron wireframe |
| 11 | Octahedron solid |
| 12 | Tetrahedron wireframe |
| 13 | Tetrahedron solid |
| 14 | Icosahedron wireframe|
| 15 | Icosahedron solid |
| 16 | Pin solid (order reversed) |
| 17 | Pin wireframe (order reversed) |
| 18 | Cylinder wireframe |
| 19 | Cylinder solid |
| 20 | Square wireframe |
| 21 | Square solid (default Grid shape) |
| -- | -- |
|10000+ | 3D model in `User\_Global_\models` |

*3D model files start at `np_geometry_id` = 10000, lower numbers reserved for built-in geometries.

***

## Node `np_topo_id`
| id | Name | Description |
| --- | --- | --- |
| 1 | Cube | facets are individual `subspace` (0-5) coord systems |
| 2 | Sphere | GIS coords compatible with KML, surface is `translate_z` = 0.0 |
| 3 | Torus | donut shape with inner and outer radius `ratio`|
| 4 | Cylinder | cylindrical coords |
| 5 | Pin | default root glyph shaped as icecream cone, `translate_x` is height | 
| 6 | Rod | cylinder shape, but coords similar to pin but does not scale children | 
| 7 | Point | similar to Sphere topo, but center is `translate_z` = 0.0 vs surface |
| 8 | Plane | 3D cartesian coords and scale does not affect children size |
| 9 | Zcube | akin to Cube topo, but with zero surface offset from center |
| 10 | Zsphere | akin to KML coords but with `translate_z` = 0.0 at center point |
| 11 | Ztorus | akin to a torus with zero thickness, despite how it is drawn  |
| 12 | Zcylinder | akin to cylindrical coords but with radius = 0.0 |
| 13 | Zrod | akin to Zcylinder but scale does not affect scale/size of children |
| 14 | Spiral | a conical spiral with params for inner/outer radius and height |
| 15 | Video | running time-lapse of video sequence (Edge-AI) |

*The grids (topo = plane) and most Z-topo types do NOT affect children size (`scale_x/y/z`). But they DO affect the children's `translate_x/y/z` position. This allows for compacting/expanding the relative position (eg. height) of distributed (root) nodes on a grid or Z-topo type.


***

## Node **`np_palette_id`**

- Press '7' key to see a viz of all palettes.
- The first two palettes (`np_palette_id` = 0 and it's inverse id = 1) are a set of 20 distinct colors.
- All other palettes are smooth gradients with a `np_color_id ` range of 0-127.
  - Most gradients are simple (eg. blue to green), except the 'rainbow heatmap'.
- Inverted is the same RGB values subtracted from 255.
  - eg. Red (RGB) = `255,0,0` inverse is `0,255,255`.
- Note that (transparency) `color_a` alpha is not affected by `np_palette_id` nor `np_color_id`.

| Value | Range | Description |
| --- | --- | --- |
| 0 | 0-19 | 20 distinct colors |
| 1 | 0-19 | 20 distinct colors inverted |
| 2 | 0-127 | rainbow heatmap |
| 3 | 0-127 | rainbow heatmap inverted |
| 4 | 0-127 | blue to green |
| 5 | 0-127 | blue to green inverted |
| 6 | 0-127 | green to red |
| 7 | 0-127 | green to red inverted |
| 8 | 0-127 | blue to red |
| 9 | 0-127 | blue to red inverted |
| 10 | 0-127 | purple to yellow |
| 11 | 0-127 | purple to yellow inverted |
| 12 | 0-127 | black to red |
| 13 | 0-127 | black to red inverted |
| 14 | 0-127 | black to green |
| 15 | 0-127 | black to green inverted |
| 16 | 0-127 | black to blue |
| 17 | 0-127 | black to blue inverted |
| 18 | 0-127 | white to red |
| 19 | 0-127 | white to red inverted |
| 20 | 0-127 | white to green |
| 21 | 0-127 | white to green inverted |
| 22 | 0-127 | white to blue |
| 23 | 0-127 | white to blue inverted |
| 24 | 0-127 | greyscale |
| 25 | 0-127 | greyscale inverted |


***

## Node **`np_color_id`**

- Most palettes are smooth gradients with `np_color_id ` range of 0-127.
- However, the default `np_palette_id` = 0 is 20 distinct colors as shown below:

| Value | RGB | Color |
| --- | --- | --- |
| 0 | 50,101,101 | Caribbean current (default) |
| 1 | 0,255,0 | Green |
| 2 | 255,0,0 | Red |
| 3 | 0,0,255 | Blue |
| 4 | 255,255,0 | Yellow |
| 5 | 152,0,255 | Electric violet |
| 6 | 255,168,0 | Orange (web) |
| 7 | 0,255,255 | Cyan |
| 8 | 255,0,255 | Fuchsia (magenta) |
| 9 | 0,153,0 | Forest Green |
| 10 | 185,153,102 | Lion (gold) |
| 11 | 255,180,255 | Mauve (pink pearl) |
| 12 | 0,152,255 | Dodgers blue (sky blue) |
| 13 | 185,255,0 | Lime |
| 14 | 152,0,0 | Penn red (dark red) |
| 15 | 127,127,127 | Gray (grey) |
| 16 | 127,127,255 | Tropical indigo (lavendar) |
| 17 | 197,82,0 | Tawny (rust) |
| 18 | 0,0,0 | Black |
| 19 | 255,255,255 | White |

*Color names based on: https://coolors.co with some (alternate names).


***

## Node `tag_mode` for Glyph, Link and Grid

The `tag_mode` sets the active display mode of a node's text tag.  Such as size, font, box style and hide/show. It is a hex encoded value converted to int32 type in the CSV/DB tables.

The first 2 bytes are the size, 3rd byte is font, 4th byte (least significant) is box style and hide/show.

Easiest way is to save a scene with the desired `tag_mode` and cut-n-paste the value into your code, here are a couple examples:

| Node `tag_mode` (int32) | Hex (equivalent) | Description |
| --- | --- | --- |
| 65536016 | `0x03E80010` | white text & colored outline, hidden |
| 65536017 | `0x03E80011` | white text & colored outline, shown |
| 65536032 | `0x03E80020` | node colored text (no outline), hidden (default) |
| 65536033 | `0x03E80020` | node colored text (no outline), shown |
| 129695776 | `0x07BB0020` | 2X size, node colored text (no outline), shown |
| 129696017 | `0x07BB0111` | 2X size, white text & colored outline, bold font, shown |

See the cheatsheet (press '?' key) to modify text tags.

Lastly, each camera has it's own (global) tag properites which control size ('Z' key) and proportional scale mode ('Alt+Z' key).


***

## (Global) Node `tag_mode` for Camera

Camera node `tag_mode` sets the global tag display mode (per camera).  Such as relative size and hide/show **ALL**. It is a hex encoded value converted to int32 type in the CSV/DB tables (same as other nodes above).

Here are the key mode examples (same scale factor):

| Camera `tag_mode` (int32) |  Hex (equivelant) | Description  |
| --- | --- | --- |
| 65536032 | 03E80020 | Hide All |
| 65536033 | 03E80021 | Fixed size (relative to the screen) |
| 65536034 | 03E80022 | Glyph scale (billboard style) |
| 65536035 | 03E80023 | Distance scale (logarithmic based on cam distance) |

*The upper 2 bytes are a global scale factor (proportional size), across all modes.