----
## Native Table - Field Constants

- `np_node` table
  - [`type`](#node-type-constants) - scene node types include camera, glyph, grid or link.
  - [`np_topo_id`](#node-np_geometry_id-primitives) - glyph's topological space (child coordinate space).
    - Topology and Geometry are not the same and set separately!
  - [`geometry_id`](#node-np_topo_id) - shape drawn (hard-coded primitive or 3D model).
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
| Value | Node Type | Description |
| --- | --- | --- |
| 1 | camera| Camera (default scene has 4 cameras) |
| 5 | glyph | Glyph objects have geometry and topology |
| 6 | grid | Grid (either main grid or a subgrid) |
| 7 | link | Link between two nodes (glyph and/or grid), use `ratio` for thickness |

## Node `np_geometry_id` (primitives)
|Number|Geometry Name| Number|Geometry Name|
| --- | --- | --- | --- |
|0 | Cube wireframe|1 | Cube solid|
|2 | Sphere wireframe|3 | Sphere solid|
|4 | Conewireframe|5 | Cone solid|
|6 | Torus wireframe|7 | Torus solid|
|8 | Dodecahedron wireframe|9 | Dodecahedron solid|
|10 | Octahedron wireframe|11 | Octahedron solid|
|12 | Tetrahedron wireframe|13 | Tetrahedron solid|
|14 | Icosahedron wireframe|15 | Icosahedron solid|
|16 | Pin solid (order reversed) |17 | Pin wireframe (order reversed) |
|18 | Cylinder wireframe|19 | Cylinder solid|
|20 | Square wireframe|21 | Square solid (default Grid shape)|
| -- | -- | -- | -- |
|10000+ | 3D model in `User\_Global_\models` |


## Node `np_topo_id`
| Name | Number | Description |
| --- | --- | --- |
| 1 | Cube | has six `subspace` (0-5) coord systems, one for each facet of the cube |
| 2 | Sphere | GIS coords compatible with KML, surface is `translate_z` = 0.0 |
| 3 | Torus | donut shape with inner and outer radius `ratio`|
| 4 | Cylinder | cylindrical coords |
| 5 | Pin | default root glyph shaped as icecream cone, `translate_x` is height | 
| 6 | Rod | cylinder shape, but coords similar to pin but does not scale children | 
| 7 | Point | similar to Sphere topo, but center is `translate_z` = 0.0 vs surface |
| 8 | Plane | 3D cartesian coords and does not scale children |
| 9 | Zcube | Each cube face is a topo 'subspace' 0-5 |
| 10 | Zsphere | spherical coords with z scaling |
| 11 | Ztorus | default branchLevel = 1 attached to glyph |
| 12 | Zcylinder | cylindrical coords |
| 13 | Zrod | topo rod that orients itself to world coords |
| 14 | Spiral | morphs from torus to conical spiral |
| 15 | Video | video sequence (Edge-AI) |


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


## Node **`np_color_id`**

- Most palettes are smooth gradients with `np_color_id ` range of 0-127.
- `np_palette_id` = 0 is 20 distinct colors as shown below.
  - `np_palette_id` = 1 is inverted, eg. Red's RGB inverse is `0,255,255`.

| Value | RGB | Color |
| --- | --- | --- |
| 0 | 50,101,101 | default grey |
| 1 | 0,255,0 | green |
| 2 | 255,0,0 | red |
| 3 | 0,0,255 | blue |
| 4 | 255,255,0 | yellow |
| 5 | 152,0,255 | purple |
| 6 | 255,168,0 | gold |
| 7 | 0,255,255 | cyan |
| 8 | 255,0,255 | magenta |
| 9 | 0,153,0 | dark green |
| 10 | 185,153,102 | tan |
| 11 | 255,180,255 | pink pearl |
| 12 | 0,152,255 | sky blue |
| 13 | 185,255,0 | lime green |
| 14 | 152,0,0 | blood red |
| 15 | 127,127,127 | grey |
| 16 | 127,127,255 | lavendar |
| 17 | 197,82,0 | rust |
| 18 | 0,0,0 | black |
| 19 | 255,255,255 | white |
