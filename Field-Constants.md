----
## Native Table Field Constants

- `np_node` table
  - [`type`](#node-type-constants) - node `type` can be a camera, glyph, grid or link.
  - [`np_topo_id`](#node-np_geometry_id-primitives) is the glyph's topological space (child coordinate space).
    - Topology and Geometry are not the same and set separately!
  - [`geometry_id`](#node-np_topo_id) is the shape drawn (hard-coded primitive or 3D model).
  - [`np_palette_id`](#node-np_palette_id) is the color palette used by the node.
    - `np_color_id` is the color index within the palette.
  - [`tag_mode`](#node-tag_mode) (encoded) text tag display attributes: hide/show, font, size, box style.
  - Also see [Native Tables](Native-Tables#np_node) for node scene graph overview.
- `np_globals`
  - fullscreen
  - menu mode
- `np_ch-map`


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
|Cube | 1 | six facet (`subspace`) coord system for each side of cube |
|Sphere | 2 | spherical coords compatible with KML|
|Torus | 3 | default branchLevel = 1 attached to glyph, uses `ratio`|
|Cylinder | 4 | cylindrical coords |
|Pin | 5 | default root glyph shaped as icecream cone|
|Rod | 6 | similar to cylinder and glyph|
|Point | 7 | spherical coords with no offset or scale|
|Plane | 8 | no offset, no scale, cartesian coords|
|Zcube | 9 | Each cube face is a topo 'subspace' 0-5|
|Zsphere | 10 | spherical coords with z scaling|
|Ztorus | 11 | default branchLevel = 1 attached to glyph|
|Zcylinder | 12 | cylindrical coords|
|Zrod | 13 | topo rod that orients itself to world coords|
|Spiral | 14 | morphs from torus to conical spiral|
|Video | 15 | video sequence (Edge-AI)|