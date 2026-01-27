**_Forests of topological trees with links!_**

The `np_node` table defines the datascape [hyperglyph hierarchy and links](#hyperglyph-hierarchy--links) with their attributes (geometry, color, texture, etc.) and is the ONLY table needed for a datascape. Other (optional) tables provide text tags, track animation and global user settings, overview here:

- [Native Tables - np_node](Native-Tables#np_node) complete list of all fields (and table relationships).

Below is descriptive details on (a subset of) node fields.

----

### [Hyperglyph Hierarchy & Links](#hyperglyph-hierarchy--links) - trees with links!
  - [`np_node_id`](#) - Unique node identifier (within the session, see `record_id` for persistent identifier).
  - [`parent_id`](#) - Specifies the `np_node_id` of the parent that the node is attached to (A-end for links).
  - [`child_id`](#) - Specifies the `np_node_id` of the B-end of a link, otherwise 0.

----
### **`np_node`** Table Field Constants

- [`type`](#type) - scene node types include camera, glyph, grid and link.

### [Coordinates](`#coordinates`)
- [`translate_x/y/z`](`#translate`) - 
  - [`glyph Position`](`#glyph-position`) - 
  - [`camera Position`](`#camera-position`) - 
- [`rotate_x/y/z`](`rotate`) - 
- [`scale_x/y/z`](`np_scale_xyz`) - 
  - [`ratio`](`ratio`) - 
- [`np_topo_id`](#np_topo_id) - glyph's topological space (child coordinate space).
  - Topology and Geometry are not the same and set separately!

- [`geometry_id`](#np_geometry_id) - shape drawn (hard-coded primitive or 3D model).


### [Channel & Tracks](#channels--tracks) - 
  - [`np_ch_in_id`](``) - 
  - [`np_ch_out_id`](``) - 

### Color and Texture
- [`np_palette_id`](#np_palette_id) - color palette used by the node.
  - [`np_color_id`](#np_color_id) - color index within the palette.
- [`np_texture_id`](`np_texture_id`) - 

----
### [Auxillary Attributes](#auxillary-attributes) - specific to node `type` and/or `topo`
  - [`aux_a_x/y/z`](#auxillary-attributes) - grid spacing, spiral topo params.
  - [`aux_b_x/y/z`](#auxillary-attributes) - spiral topo params.

----
### [Text Tags](#text-tags) - 
  - [`tag_id`](#tag_id) - 
  - [`tag_mode`](#tag_mode) - (encoded) text tag display attributes: size, font, box style, hide/show.

***

### **`type`**
| id | Node Type | Description |
| --- | --- | --- |
| 1 | camera| view 'lookat' (default scene has 4 cameras) |
| 5 | glyph | element of a hyperglyph (topological tree hierarchy) |
| 6 | grid | main grid (world) or subgrid (sub-world). |
| 7 | link | connection between any two nodes (graph 'edge'). |


***

### `np_geometry_id`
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

*3D model files start at `np_geometry_id` = 10000, lower numbers reserved for built-in primitives.

***

### `np_topo_id`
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
| 14 | Spiral | conical spiral with inner radius, outer radius and height |
| 15 | Video | running time-lapse of video sequence (Edge-AI) |

*The grids (topo = plane) and most Z-topo types do NOT affect children size (`scale_x/y/z`). But they DO affect the children's `translate_x/y/z` position. This allows for compacting/expanding the relative position (eg. height) of distributed (root) nodes on a grid or Z-topo type.

***

### **`np_palette_id`**

<img width="608" height="540" alt="GaiaViz-Color palettes" src="https://github.com/user-attachments/assets/1bf1b16c-0b59-4a8c-b537-10bb002caffb" />

- Press '7' key to see a viz of all palettes.
- The first two palettes (`np_palette_id` = 0 and it's inverse id = 1) are a set of 20 distinct colors.
- All other palettes are smooth gradients with a `np_color_id ` range of 0-127.
  - Most gradients are simply 2 colors (eg. blue to green), except the 'rainbow heatmap'.
- Inverted is the same RGB values subtracted from 255.
  - eg. Red (RGB) = `255,0,0` inverse is `0,255,255`.

> [!Note]
> that (transparency) `color_a` alpha is not affected by `np_palette_id` nor `np_color_id`.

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

### **`np_color_id`**

- Most palettes are smooth gradients with `np_color_id ` range of 0-127.
- However, the default `np_palette_id` = 0 is 20 distinct colors as shown below:

IMPORTANT: If node 'color_r/g/b' are all 0, then they are (auto) set based on `np_palette_id` and `np_color_id`.

| Value | RGB | Color |
| --- | --- | --- |
| 0 | 50,101,101 | Caribbean current (default) |
| 1 | 0,255,0 | Green |
| 2 | 255,0,0 | Red |
| 3 | 0,0,255 | Blue |
| 4 | 255,255,0 | Yellow |
| 5 | 152,0,255 | Electric violet |
| 6 | 255,168,0 | Orange |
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

### `tag_mode`

Tag style and size are determined by two factors:
- Each glyph node's 'tag_mode' encodes its individual style (font, box style, hide/show and size).
- Each camera has settings for a scene-wide size multiplier (applied to all tags).

Simplest method is to save a scene with the desired `tag_mode` and cut-n-paste the value into your table (or code), details here:

- [**Text Tags**](Text-Tags) - Label usage (within the GUI) and tag `title` format options.

#### `tag_mode` for Glyph, Link and Grid

The `tag_mode` sets the active display mode of a node's text tag (size, font, box style and hide/show). It is a hex encoded value stored as int32. In hex, the upper 2 byte word is tag size, 3rd byte is font type, 4th byte (least significant) is box style (upper nibble) and hide/show (lower nibble).

Tip: Convert the `int` to `hex` and vice versa in order to programmatically process it.

| Tag Size | Font Type | Box Style | Show/Hide |
| --- | --- | --- | --- |
| 1st 2 bytes (upper word) | 3rd byte | 4th byte upper nibble | 4th byte lower nibble |
| `0xFFFF0000` | `0x0000FF00` | `0x000000F0` | `0x0000000F` |
| 16-bit | 8-bit | 4-bit | 4-bit |

Examples:
| Node `tag_mode` (int32) | Hex (equivalent) | Description |
| --- | --- | --- |
| 65536016 | `0x03E80010` | white text & colored outline, hidden |
| 65536017 | `0x03E80011` | white text & colored outline, shown |
| 65536032 | `0x03E80020` | node colored text (no outline), hidden (default) |
| 65536033 | `0x03E80021` | node colored text (no outline), shown |
| 129695776 | `0x07BB0020` | 2X size, node colored text (no outline), shown |
| 129696017 | `0x07BB0111` | 2X size, white text & colored outline, bold font, shown |

***

#### Global Tag Scale Factor

Each camera controls a global tag scale factor and scale mode (including hide all):

  - Camera `tag_mode` sets the multiplier mode.
    - `Alt+Z` changes tag scale mode.
  - Camera `scale_z` is the global tag size multiplier.
    - `Z` key increases global tag size factor (`Shift+Z` decreases).

| Camera `tag_mode` (int32) |  Hex (equivelant) | Description  |
| --- | --- | --- |
| 65536032 | `0x03E80020` | Hide All |
| 65536033 | `0x03E80021` | Fixed size (relative to the screen) |
| 65536034 | `0x03E80022` | Glyph scale (billboard style) |
| 65536035 | `0x03E80023` | Distance scale (logarithmic based on cam distance) |

The upper 2 bytes (1st word) is the global scale factor (proportional size) of all tags.  The 4th byte is global scale mode.

Hint: See the cheatsheet (press '?' key) to manually modify tags.

----
### Hyperglyph Hierarchy & Links

_A forest of trees with links!_

- `np_node_id` - node identifier (within the table).
- `type` - camera, glyph, grid or link.
- `parent_id` - node's parent `np_node_id` (tree hierarchy).
- `child_id` - link B-end (the A-end is defined by `parent_id`).

Tree hierarchy is defined in the [**np_node**](Native-Tables#np_node) table using the '**parent_id**' field which corresponts to the parents **np_node_id** (**primary key**) in the first column. 

Links have two ends, the A-end is defined by **parent_id** and the B-end is defined by **child_id**.

The table read process is agnostic to record order. Orphan nodes (child nodes that precede their parent) are sorted and attached after reading the entire file (or discarded if no parent exists).

#### `np_node_id`

The **np_node_id** field is used to build the topo tree hierarchy and is unique within the table (and scene). 

In general, (most) nodes create a new object on import and are re-assigned ID's.  Two exceptions are the primary main camera and main grid which are never re-created, but are updated. All others nodes are assigned session unique IDs.  Which means that you can merge multiple datasets.

Note that if you save a file, then read it back in, delete and/or add some nodes, then re-save, you will get a different set of IDs. To keep track of nodes over multiple sessions, use **record_id** (with **np_table_id**). 

#### `parent_id`

The parent ID determines the tree hierarchy.  Root-Nodes are set to zero, all child nodes must specify the 'parent_id', which is the only parameter used to build the hierarchy.

#### `child_id`

The **child_id** has two uses:
 - It specifies which branch was last traversed (for user navigation behavior).
 - For links, it defines the **B-end**, for details see node [**type = link**](Native-Tables#type).

`branch_level`

Root nodes have 'branch_level' = 1. The level increases with each additional child branch, ie: the primary torus (on a default pin) is set to level = 2.  All grids (regardless of location in a hierarchy) have branch_level = 0, which resets their attached root nodes to level 1.

Note that the **branch_level** is automatically set during the import process. Which is to say that the **branch_level** field is simply for convieance when 3rd party tools are used to process the tables.

----
### Coordinates

Related docs:
- [Topo Coordinates](Topo-Coordinates) for detailed description!

Also see:
- [KML `<Model>`](https://developers.google.com/kml/documentation/kmlreference?csw=1#model) - specification in the Google KML docs.

The following table describes the coordinate system for a KML based Sphere in comparison to a Torus. The range for the two are the same, except for translate_y where the Torus has a range of -180 to 180 latitude vs KML -90 to +90 deg. Cube and Grid topo coordinates are the same as a Torus. Latitude values greater then +/- 90 degrees are wrapped onto the Sphere, (causes upside down object.) For detail see 'Topologies & Coordinates' section.

<table width="720" border="1" cellspacing="0" cellpadding="0">
  <tr>
    <td><div align="center"><span class="style1">order</span></div></td>
    <td><div align="center"><span class="style1">field_name</span></div></td>
    <td><div align="center"><span class="style1">kml_name</span></div></td>
    <td><div align="center"><span class="style1">kml_lo</span></div></td>
    <td><div align="center"><span class="style1">kml_hi</span></div></td>
    <td><div align="center"><span class="style1">torus_lo</span></div></td>
    <td><div align="center"><span class="style1">torus_hi</span></div></td>
  </tr>
  <tr>
    <td><div align="center"><span class="style1">1</span></div></td>
    <td><div align="center"><span class="style1">translate_x</span></div></td>
    <td><div align="center"><span class="style1">longitude</span></div></td>
    <td><div align="center"><span class="style1">-180</span></div></td>
    <td><div align="center"><span class="style1">180</span></div></td>
    <td><div align="center"><span class="style1">-180</span></div></td>
    <td><div align="center"><span class="style1">180</span></div></td>
  </tr>
  <tr>
    <td><div align="center"><span class="style1">2</span></div></td>
    <td><div align="center"><span class="style1">translate_y</span></div></td>
    <td><div align="center"><span class="style1">latitude</span></div></td>
    <td><div align="center"><span class="style1">-90</span></div></td>
    <td><div align="center"><span class="style1">90</span></div></td>
    <td><div align="center"><span class="style1">-180</span></div></td>
    <td><div align="center"><span class="style1">180</span></div></td>
  </tr>
  <tr>
    <td><div align="center"><span class="style1">3</span></div></td>
    <td><div align="center"><span class="style1">translate_z</span></div></td>
    <td><div align="center"><span class="style1">altitude</span></div></td>
    <td><div align="center"><span class="style1">0</span></div></td>
    <td><div align="center"><span class="style1">none</span></div></td>
    <td><div align="center"><span class="style1">none</span></div></td>
    <td><div align="center"><span class="style1">none</span></div></td>
  </tr>
  <tr>
    <td><div align="center"><span class="style1">4</span></div></td>
    <td><div align="center"><span class="style1">rotate_y</span></div></td>
    <td><div align="center"><span class="style1">heading</span></div></td>
    <td><div align="center"><span class="style1">0</span></div></td>
    <td><div align="center"><span class="style1">360</span></div></td>
    <td><div align="center"><span class="style1">0</span></div></td>
    <td><div align="center"><span class="style1">360</span></div></td>
  </tr>
  <tr>
    <td><div align="center"><span class="style1">5</span></div></td>
    <td><div align="center"><span class="style1">rotate_x</span></div></td>
    <td><div align="center"><span class="style1">tilt</span></div></td>
    <td><div align="center"><span class="style1">0</span></div></td>
    <td><div align="center"><span class="style1">180</span></div></td>
    <td><div align="center"><span class="style1">0</span></div></td>
    <td><div align="center"><span class="style1">180</span></div></td>
  </tr>
  <tr>
    <td><div align="center"><span class="style1">6</span></div></td>
    <td><div align="center"><span class="style1">rotate_z</span></div></td>
    <td><div align="center"><span class="style1">roll</span></div></td>
    <td><div align="center"><span class="style1">-180</span></div></td>
    <td><div align="center"><span class="style1">180</span></div></td>
    <td><div align="center"><span class="style1">-180</span></div></td>
    <td><div align="center"><span class="style1">180</span></div></td>
  </tr>
</table>

### Translate

Position is based on translation, rotation and scale (of the parent.) Root nodes are relative to the global origin. Child node coordinates are relative to (or inherent) there parents position and topo type.

'topo' types include default, cube, sphere, torus, surface, pin and grid. Each defines a coordinate system with a unique set of operations that transform the position, orientation and scale of any attached child nodes.

Some topo types, (such as a 'cube') have multiple local coordinate systems. The child node 'facet' value tracks which system, (or cube side to use.)
See 'Cube - Key Table' appendix and 'Coordinates & Topologies' section.

Radial offset is 'translate_z' for a torus.

Translational velocity is set by 'translate_rate_x/y/z' and is the delta distance applied per cycle, (typically 60 cycles per second.) Nodes may be restricted (or wrapped) by both local node limits imposed and/or the parent topo type limits.

Typically you do not assign a 'translate_rate' to a root-node as it will continue to move until it disappears by leaving the scene boundaries, (at the clipping planes.) However, child nodes will typically limit or wrap there coordinates when boundaries are hit, (depends on parent topo type.)

----
### Rotate

The **rotate_x/y/z** sets the node orientation with units in degrees. Order of operation is:

1st rotate about z-axis by the Heading, rotate_y
2nd rotate about x-axis by the Tilt, rotate_x
3rd rotate about z-axis(again) Roll, rotate_z

Camera 'Tilt' differs from all other objects in that the 'rotate_x' axis is inverted. A value of 0 results in a view looking straight down the -z axis, basically looking straight down on a map.  At x = 90 deg the cam will rotate CCW about the x-axis and look at the horizon towards North (with Heading rotate_y = 0.) Effectively this is a 'Right-Handed' coordinate system for rotation, (with an inverted up vector.) Translation is still a 'Left-Handed' coordinate system. Compatible with the google KML '<Camera>' standard.

Objects (other then the camera) use a 'Left-Handed' coordinate system for rotation (and translation.) An object with zero Tilt will be upright. At rotate_x = 45 deg the object will lean towards North, (with Heading = 0).

rotate_y Heading range is 0 to 360 deg, North = 0, E=90, S=180, W=270.
rotate_z Roll range is -180 to +180 deg.

'x' axis of a child node can be used to set the spacing of toroids around there parent. 'y' axis will spin the torus, not very noticeable unless it has a texture map or is assigned a different primitive.

Rotational velocity is set by 'rotate_rate_x/y/z' and is applied (added) to the 'rotate' orientation every cycle.

Orientation and position of nodes, (other then the camera,) are compatible with the google KML '<Model>' specification. The altitude units are not the same. Instead of feet (or meters) altitude is specified relative to the circumference, altitude units are 1 to 1 with translate_x at the equator.

Cameras use the '<Camera>' KML coordinate system which differs in that the 'Tilt' x-axis is inverted, (and camera up vector.) See 'Camera Position” in this appendix for further detail.

----
### Camera Position

Position is set using 'translate_x/y/z' and 'rotate_x/y/z' for orientation.

Tilt is 'rotate_x', straight down is 0.0 deg, horizon is 90 deg, up is 180.
Heading is 'rotate_y', North is 0.0 deg, E 90, S 180, W 270.
Roll is 'rotate_z', CW is 0 to 180 deg and CCW is 0 to -180.0 deg.  

Note that the x-axis 'tilt' is essentially a flipped axis, and is therefore a right-handed coordinate system. This is an exception, the rest of the coordinates are all left-handed systems.

Note that the 'rotateVec_x/y/z/s' parameter should be ignored, it is a unit vector calculated from 'rotate' and is automatically updated.

There are multiple cameras available to the user. There is a single root camera that all other cameras are attached to as child nodes. New child camera's may be created or existing child cams may be deleted. The Root-Camera is locked and cannot be deleted. By default there are four child cams attached to the Root-Camera.

The coordinate system is designed to be compatible with the Google KML standard for a '<Camera>', not to be confused with '<LookAt>'. For detail see 'Topology & Coordinates' section in this document.

Also see the `<Model>` specification in the Google KML docs:

https://developers.google.com/kml/documentation/kmlreference?csw=1#model

*At this time, all cameras coordinates are relative to the World Origin, which is flat cartesian space, (non-spherical coordinates.) Future updates will allow for attaching a camera to any node. Attaching a camera to a parent with a Sphere topo type would result in polar coordinates.

---
### `np_scale_x/y/z`

Relative object size is set by `scale_x/y/z`. A scale value of 0.5 is equivalent to a 50% reduction, default is 1.0 which results in no change in size.  Scale is inherited from the parents in the hyperglyph topo tree hierarchy (cumulative and non-uniform).

Valid scale values can be very small or large. An (odd axes) negative value results in an inversion of the geometry (inside-out), including all child nodes of the current node (think inheritance, if you know OOP). Individual axes may have different scale values (non-uniform scaling), which causes an object to appear stretched or squished. For uniform scaling the x, y and z values must be identical (throughout the tree).

In general `scale_rate_x/y/z` is used internally by the application, but is rarely practical if set to a value other then zero.  Otherwise continuos scaling will occur and an object will slowly/quickly become too large or too small, (watch out Alice).

---
#### `ratio`

The `ratio` sets the inner and outer radius of a torus (and width of a `rod` topo or **`link`** node). Typical range is between 0.01 and 1.0, where 1.0 is a torus without the donut hole and 0.01 is a very thin ring, (default ratio is 0.1 = 10% of the outer radius).

---
### `color_r/g/b/a`

`color_r/g/b/a`
Sets the RGBA of a node and is usually based on the 'color_index' that maps to a palette of colors, default palette has 20 colors, larger index numbers are mapped into the palette range. T

`color_a`
Sets the alpha transparency and is not set by the '**color_index**'. Texture maps can be RGBA with per pixel alpha values.

Note that you may set the color to any custom RGBA you choose, but if the user changes the color, the custom color will be lost.

`color_id`

`np_palette_id`

----
### Text Tags

`record_id`

Because the node 'id' is subject to automatic re-assignment by the app, the 'record_id' is provided for the user to keep track of the orginal (internal or external) record that the node represents. It is retained by the node and is not modified by the application. This may be used in conjuction with **np_table_id** to reference which external DB table the record originates.

`np_table_id`

Both the **np_table_id** and **np_record_id** are used to attach tags to nodes. So they need to match across tables (**np_tag** & **np_node**).

*In the future we plan to switch to using the *np_tag_id** (adding it to the **np_node** table) to attach tags to nodes, as this will allow for multiple tags to belong to a single external record.

`title`

The tag title can be plain (ASCII) text or formatted as a URL path.  For details see: [Text Tags](Text-Tags) usage.

----
### Channels & Tracks

Channels map track data to node attributes to modulate (animate) objects position, scale, color, etc.  Each node has an input channel (**np_ch_input_id**) that corresponds to the **np_chmap** table (**channel_id**).  Multiple nodes can share the same channel input, but only one node can use a (**np_ch_output_id**).

A single channel can map multiple tracks to a single node. In example, move a node using GPS data by mapping 3 tracks to: translate_x, translate_y & translate_z.

*Tip: You can load an image sequence and play it back by creating an **np_track** table with the **texture_id** sequence and assign it to a node with **np_ch_input** defined in the **np_ch** table.

----
### `np_texture_id`

The `np_texture_id` specifies which texture map to apply to an object. The **`np_asset`** table maps the  `np_texture_id` to the image source (file, IO video input, etc...). 

We use the [FreeImage](https://freeimage.sourceforge.io/features.html) library to load textures, which supports a large variety of image formats. 

Note that _**Legacy support**_ for file loading first scans the `User/_Global_/images` folder for files named mapXXXX.jpg and then loads files (in the same folder) in alphabetical order. It will also load textures when loading a 3D model (as specified in the model file) and any files specified in the (new) **`np_asset`** table.  The root-grid default is `np_texture_id` = 1 corresponding to `map00001.jpg`. All other nodes have a default of `np_texture_id` = 0 (no texture). 

*Note that the max texture dimensions depends on GPU hardware, a typical GPU today (vintage 2024) will support between 4096x4096 to 16384x16384. If the image exceeds the max, then it will be down-scaled. Automatic downscaling also occurs if GPU RAM is starting to get full.

Both RGB and RGBA is supported.

----
TODO: Add docs for `np_globals` and `np_ch-map` field values.