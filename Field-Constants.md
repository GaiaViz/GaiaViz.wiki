----
## Field Constants

- np_node table
  - type - camera, grid, glyph, link
  - Topology and Geometry (similar, but not the same)
    - topology is the spatial distribution of the child nodes
       - cube, cylinder, sphere, torus...
    - geometry is the shape used (hard-coded primitive or 3D models)
       - cube wireframe, cube solid, cylinder wireframe... sphere.. torus...
  - palette_id
  - color_id
  - tag_mode (encoded)
- np_globals
  - fullscreen
  - menu mode
- np_ch


***

## Available geometry types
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
|16 | Pin (icecream cone) solid|17 | Pin (icecream cone) wireframe|
|18 | Cylinder wireframe|19 | Cylinder solid|
|20 | Square wireframe|21 | Square solid (default Grid shape)|
| -- | -- | -- | -- |
|10000+ | for 3D models |

## Available topology types
| Name | Number | Description |
| --- | --- | --- |
|Cube | 1 | six facet coord system for each side of cube|
|Sphere | 2 | spherical coords compatible with KML|
|Torus | 3 | default branchLevel = 1 attached to glyph|
|Cylinder | 4 | cylindrical coords|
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
|Video | 15 | video sequence (AI recognition)|