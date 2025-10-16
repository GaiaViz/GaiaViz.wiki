The datascape is stored as a set of 'Native Tables' in CSV format.  You can manually create a scene within the app or programatically generate the tables using external tools (eg. Python, PHP, R, etc.)

_**A node table is the only table required to create a scene!**_

----

Scene Graph:
- [**np_node**](#np_node) - Cameras, grids, and hyperglyph trees with links.
- [**np_tag**](#np_tag) - Text Tag (node labels) can open a URL, File or App.
- [**np_asset**](#np_asset) - Name and paths for texture maps and 3D models.

Animation:
- [**np_ch-map**](#np_ch-map) - Channel Map wires track data to node attributes.
- [**np_ch-tracks**](#np_ch-tracks) - Track data (eg. EEG/EKG, GPS, IoT...).

User Environment:
- [**np_globals**](#np_globals) - User settings (GUI layout, OSC ports...)
- [**np_preset**](#np_preset) - Quick access datasets name and path (1, 2 & 3 key).

Related docs:
- [**CSV Format**](CSV-Conventions) - native CSV file syntax!!!!
- [**Datascape Folders**](Datascape-Folders) - file organization of CSV tables, images, 3D models, etc.
- [**Node Field Descriptions**](Node-Field-Descriptions) -  descriptive detail on `np_node` field attributes.

----
## Overview

The datascape is a custom type of **[Scene Graph](https://en.wikipedia.org/wiki/Scene_graph)**, a forest of trees, but with the exception that **link** nodes can span any two nodes in the scene (unrestricted graph). The primary table is the [np_node](#np_node) table, which defines visual attributes and tree hierarchy. Auxiliary assets such as **texture maps** and **3D models** are referenced by the nodes **np_texture_id** and **np_geometry_id**. Animation channel (**np_ch_in_id**) is set per node and can be a combo of tracks [np_ch-tracks](#np_ch-tracks) specified by the channel map table [np_ch-map](#np_ch-map).

Each dataset has it's own (unique) folder named for the dataset.  The default location is with the app in the `./User/` subfolder and organized by date and timestamp, eg:

- `./User/Prototypes/2024-02-16/proto-20240216T080607/`

Of course you are encouraged to name your datasets as you wish.

There is also a `./User/_Global_/...` folder that contains (shared) assets loaded at app launch (images, 3D models, and initial user environment).

A good way to get familiar with the table structure is to create a simple scene with a couple of nodes, save it (press 'K' key) and then try changing a few attributes by editing the file '**[dataset]_np_node.csv**' using a spreadsheet program.  Then load your modified node table ('L' key) to see your changes.  Note that it is possible to merge multiple datasets by loading them into the same session.

----
### np_node

_A forest of trees with links!_

The **np_node** table ([dataset]_np_node.csv) is a snapshot of the entire scene graph.  It contains all information needed to represent the spatial characteristics of the 3D scene at the specific moment the file is generated. This includes velocity trajectories (eg. `rotate_rate_z`), but NOT track animation (stored in [`np_ch-map`](#np_ch-map) & [`np_ch-tracks`](#np_ch-tracks) tables).

Tree hierarchy is defined using the `parent_id` field which corresponts to the parents `np_node_id` in the first column. 

Links have two ends, the A-end is defined by `parent_id` and the B-end is defined by `child_id`.

The table read process is agnostic to record order. Orphan nodes (child nodes that precede their parent) are sorted and attached after reading the entire file (or discarded if no parent exists).

Also see:
- [Node Field Descriptions](Node-Field-Descriptions) ellaborates on specific field values: `type`, `np_topo_id`, `np_color_id`, etc.

| field_name | type | description |
| ----- | ---- | :---------- |
| **np_node_id** | int | Referenced by `np_parent_id` for hierarchy and `np_child_id` for links. |
| **type** | int | Node type - camera, grid, glyph, link, etc. |
| **np_data_id** | int | Reserved (auxillary table id for node specific data). |
| **selected** | int | Selection set status, 1 if part of active set, 0 if not. |
| **parent_id** | int | Node's parent `np_node_id` (tree hierarchy, link A-end, root grid = 0). |
| **branch_level** | int | All grids are level = 0 with attached root nodes starting at level = 1. |
| **child_id** | int | Link's B-end `np_node_id`. |
| **np_tag_id** | int | Not yet implemented (intended to replace record_id for matching tags). |
| **np_palette_id** | int | Color palette, which is indexed by np_color_id. |
| **np_ch_in_id** | int | Channel input (maps tracks) defined by [**`np_ch-map`**](np_ch-map) table. |
| **np_ch_out_id** | int | Reserved (channel output to tracks). |
| **ch_sync_time** | int | Reserved (time offset to synchronize channel tracks). |
| **np_palette_id_alt** | int | Alternate `np_palette_id`, (eg. grid lines color). |
| **np_color_id_alt** | int | Alternate `np_color_id`, (eg. grid lines color). |
| **aux_a_x** | float | Node `type` specific data, used for grid spacing. |
| **aux_a_y** | float | Node `type` specific ddata, used for grid spacing. |
| **aux_a_z** | float | Node `type` specific ddata, used for grid spacing. |
| **aux_b_x** | float | Node `type` specific ddata. |
| **aux_b_y** | float | Node `type` specific ddata. |
| **aux_b_z** | float | Node `type` specific ddata. |
| **color_alpha_alt** | ubyte | Alternate color alpha value, (eg. grid lines). |
| **rotate_vec_x** | float | Reserved. |
| **rotate_vec_y** | float | Reserved. |
| **rotate_vec_z** | float | Reserved. |
| **rotate_vec_s** | float | Reserved. |
| **scale_x** | float | Node scale x-axis, (negative value will invert geometry). |
| **scale_y** | float | Node scale y-axis. |
| **scale_z** | float | Node scale z-axis. |
| **translate_x** | float | Longitude position (relative to parent topo in KML coordinates). |
| **translate_y** | float | Latitude position (KML). |
| **translate_z** | float | Height (normalized unit vector at equator, non-KML altitude). |
| **tag_offset_x** | float | Offsets tag position relative to it's node. |
| **tag_offset_y** | float | ... |
| **tag_offset_z** | float | ... |
| **rotate_rate_x** | float | Rotate rate (spins objects). |
| **rotate_rate_y** | float | ... |
| **rotate_rate_z** | float | ... |
| **rotate_x** | float | Local orientation using KML coordinates. |
| **rotate_y** | float | ... |
| **rotate_z** | float | ... |
| **scale_rate_x** | float | Scaling rate (careful). |
| **scale_rate_y** | float | ... |
| **scale_rate_z** | float | ... |
| **translate_rate_x** | float | Translate (position) velocity. |
| **translate_rate_y** | float | ... |
| **translate_rate_z** | float | ... |
| **translate_vec_x** | float | Reserved. |
| **translate_vec_y** | float | Reserved. |
| **translate_vec_z** | float | Reserved. |
| **np_material_id** | int | Reserved. |
| **np_geometry_id** | int | Geometry index, hard-coded primitive or a loaded 3D model. |
| **line_width** | float | Wireframe thickness. |
| **point_size** | float | Point size. |
| **ratio** | float | Ratio of torus (inner/outer radius), also rod or link width. |
| **np_color_id** | int | Color index within the `np_palette_id` table. |
| **color_r** | ubyte | Red (RGBA) color componet. |
| **color_g** | ubyte| Green (RGBA) color componet. |
| **color_b** | ubyte | Blue (RGBA) color componet. |
| **color_a** | ubyte | Alpha transparency (RGBA) component. |
| **color_fade** | int | Reserved. |
| **np_texture_id** | int | Texture map index, see [**np_asset** table](#np_asset). |
| **hide** | int | Hides the node. |
| **freeze** | int | Freezes node animation and locks editing. |
| **np_topo_id** | int | Topology applied to nodes children. |
| **subspace** | int | Topology sub-space (eg: facet of a cube). |
| **auto_zoom_x** | float | Reserved. |
| **auto_zoom_y** | float | Reserved. |
| **auto_zoom_z** | float | Reserved. |
| **trigger_hi_x** | int | 0 = OFF, 1 = ON for set_hi_x. |
| **trigger_hi_y** | int | 0 = OFF, 1 = ON for set_hi_y. |
| **trigger_hi_z** | int | 0 = OFF, 1 = ON for set_hi_z. |
| **trigger_lo_x** | int | 0 = OFF, 1 = ON for set_lo_x. |
| **trigger_lo_y** | int | 0 = OFF, 1 = ON for set_lo_y. |
| **trigger_lo_z** | int | 0 = OFF, 1 = ON for set_lo_z. |
| **set_hi_x** | float | Restrict upper limit for translate_x (when trigger_hi_x = 1). |
| **set_hi_y** | float | Restrict upper limit for translate_y (when trigger_hi_y = 1). |
| **set_hi_z** | float | Restrict upper limit for translate_z (when trigger_hi_z = 1). |
| **set_lo_x** | float | Restrict lower limit for translate_x (when trigger_lo_x = 1). |
| **set_lo_y** | float | Restrict lower limit for translate_y (when trigger_lo_y = 1). |
| **set_lo_z** | float | Restrict lower limit for translate_z (when trigger_lo_z = 1). |
| **proximity_x** | float | Reserved. |
| **proximity_y** | float | Reserved. |
| **proximity_z** | float | Reserved. |
| **proximity_mode_x** | int | Reserved. |
| **proximity_mode_y** | int | Reserved. |
| **proximity_mode_z** | int | Reserved. |
| **segments_x** | int | Geometries (grid or wireframe) segment count. |
| **segments_y** | int | ... |
| **segments_z** | int | Vertical segments and grid layers. |
| **tag_mode** | int | Text tag style (font, size, hide...) encoded integer. |
| **np_format_id** | int | Reserved. |
| **np_table_id** | int | External table identifier (used to match tags). |
| **record_id** | int64 | External table record (row) identifier (used to match tags). |
| **size** | int | Node size in memory (currently 420 bytes). |

*All `int` and `float` types are 32bit, except for `record_id` which is 64bit.

----
### np_tag

| Field | Type | Description |
| ----- | ---- | :---------- |
| **np_tag_id** | int | The **primary key** (row id) for this table. |
| **record_id** | int | An **alternate key** refering to the external record. |
| **table_id** | int | An **alternate key** refering to the external records table (set). |
| **title** | string (UTF-8) | Node text tag label (can encode a URL or file path). |
| **description** | string | *Reserved for future use (record abstract). |

The tag `title` can be plain (ASCII) text or formatted as HTML to encode a URL or file path.  The tag display style (size, font, box outline and hide/show) is controlled by the `np_node` table's `tag_mode` per object, for details see:
- [Text Tags](Text-Tags) - `title` format examples.
- [`tag_mode`](Node-Field-Descriptions#tag_mode) - tag display style attributes.

Both the `np_table_id` and `np_record_id` are used to attach tags to nodes. So they must match across tables (**`np_tag`** & **`np_node`**).

*In the future we plan to switch to using the `np_tag_id` (in the **`np_node`** table) to attach tags to nodes, as this will allow for multiple (differing) tags that are all related to a single external record.

----
### np_ch-map

Channels map track data to node attributes to modulate (animate) objects position, scale, color, etc....  Each node has an input channel (`np_ch_input_id`) that corresponds to the **np_ch-map** table's `channel_id`.  Multiple nodes can share the same channel input.

A channel can map multiple tracks to a node. Such as GPS coordinates mapping 3 tracks to node position: `translate_x`, `translate_y` & `translate_z`.

| Field | Type | Description |
| ----- | ---- | :---------- |
| **channel_id** | int | Channel ID used by **np_ch_input**, there are typically multiple rows with same ID to form a channel set of tracks. |
| **track_id** | int |  column |
| **attribute** | string | node field 'name' attribute  |
| **track_table_id** | int | specifies which track table |
| **chmap_table_id** | int | Reserved. |
| **record_id** | int | same as in node table |

----
### np_ch-tracks

| Field | Type | Description |
| ----- | ---- | :---------- |
| **id** | int | track row ID |
| **track_1** | int/float | track 1 data |
| **track_2** | int/float | track 2 data |
| **track_[#]** | int/float | n columns of track data |
| ... | int/float | ... |

----
### **`np_asset`**

Tracks location of assets (file name and path) and maps them to node table identifiers (`np_geometry_id` and `np_texture_id`).

----
### **`np_preset`**

Stores the location of the quickload datasets (1, 2 or 3 key).
- For keyboard usage see: [Load & Save](User-Commands#load--save)

| Field | Type | Range | Description |
| ----- | ---- | ----- | :---------- |
| np_preset_id | int | 1-3 | Preset key number |
| name | UTF-8 | 0-260 chars | Dataset name |
| path | UTF-8 | 0-260 chars | Dataset base path |

----
### np_globals

> [!IMPORTANT]
> _The only thing you need to modify is the last parameter which sets the value!_

The **np_globals** table stores the user environment, such as the GUI layout and network connections (OSC port/IP).  

| Field | Type | Description |
| ----- | ---- | :---------- |
| **np_globals_id** | int | The **primary key** (row id) for this table. |
| **map_path** | string | Root data type (ie: np_gl, np_mouse, np_mouse). |
| **item_id** | int | Data instance (which window, mouse, DB, etc.) |
| **element** | string | The data item's (sub-member) element. |
| **type** | string | The **value** data type (using OSC syntax). |
| **permisions** | int | Reserved. |
| **name** | string | UI name. |
| **desc** | string | UI description. |
| **value** | string | The elements value formatted as a CSV string (set). |

Example rows for globals table:

```
1,"np_gl",1,"alpha_mode","i",0,"","","1"
...
4,"np_gl",1,"window_size_xy","ii",0,"","","964,565"
...
16,"np_osc",1,"rx_ip","s",0,"","","127.0.0.1"
...
17,"np_osc",1,"rx_port","i",0,"","","8000"
...
19,"np_browser",1,"url","s",0,"","","https://gaiaviz.com/docs/id.html?id="
```
> [!TIP]
> Set the OSC `rx_port` to `0` (zero) to allow multiple instances of the app.
>   - Or set each app instance to use unique ports to avoid conflicts.
