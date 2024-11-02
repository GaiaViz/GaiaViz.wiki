----
## Native Table - Field Constants

- `np_node` table
  - [`type`](#node-type-constants) - scene node types include camera, glyph, grid or link.
  - [`np_topo_id`](#node-np_geometry_id-primitives) - glyph's topological space (child coordinate space).
    - Topology and Geometry are not the same and set separately!
  - [`geometry_id`](#node-np_topo_id) - shape drawn (hard-coded primitive or 3D model).
  - [`np_palette_id`](#node-np_palette_id) - color palette used by the node.
    - `np_color_id` - color index within the palette.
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