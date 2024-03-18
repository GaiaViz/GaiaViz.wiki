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

## Available geometry code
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