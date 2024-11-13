Related to:
- [User Commands](User-Commands#text-tag-console)
- [Native Tables](Native-Tables)
  - [`np_tag`](Native-Tables#np_tag)
  - [`np_node`](Native-Tables#np_node)
    - [Node Field Constants - `tag_mode`](Node-Field-Constants#tag_mode)

***

- Tags are defined both in the 'np_tag' and 'np_node' tables:
  - 'np_tag' table stores the tags text in UTF8 format.
    - Partial multi-language support.
  - 'np_node' table specifies the tag style (font, size, color, etc.). 
 
- The '**table_id**' and '**record_id**' (foreign key pair) are used to match the tag to the node.
  - Multiple nodes can share a single tag.

- 'U' key opens an the external data source (optionally) specified by the tag:
  - Custom URL
  - Local file opened by the default OS handler (app specified by mime type).
  - Local app with optional command line arguments.
  - URL with 'record_id' appended as a parameter.

***

The '**Text Tag**' tool lets you manually create and modify tags:

- **Enter** key for **Tag Edit** mode:
  - **Tag Edit** mode modifies the text.
    - **Arrow** keys move the cursor.
    - **Ctrl+V** paste text from OS clipboard.
    - **Esc** switches to **Tag Style** mode.
    - **Enter** will revert to previous mode.

- **T** key toggles the **Tag Style** mode ON/OFF
  - Can select tags as usual with keyboard keys and/or mouse.
  - **H** - toggles hide/unhide.
    - **Alt+H** - hide all text tags.
  - **F** - changes the font type (**Shift+F** for previous).
  - **Z** - scales the tag size up (**Shift+Z** scales down).
  - **B** - changes the tag box style (outline or node color text).
- Camera mode (**C** key) controls scene wide tag view behavior:
  - **Z** - scales display size of all tags.
  - **Alt+Z** - changes all (visible) tags view mode, as follows:
    - **Hide All** mode '0' (does not change individual tag hide states).
    - **Fixed Size** mode '1' (akin to original behavior).
    - **Glyph Scale** mode '2' scale is directly proportional to the node view size.
    - **Distance Scale** mode '3' scales, but closer is proportionally smaller.
  - Camera tag view settings are unique to each camera.
  - Camera settings do NOT affect the tag settings.

- You can use a pointer device ([mouse, trackpad, touchscreen,](User-Commands#mouse) [zSpace Stylus](zSpace), etc.) to edit a glyphs tag.

***

- **U** - Opens the OS internet browser to the tag specific page **OR** opens local file:
  - Local files are opened using the default OS app (using the OS command line 'start [URL/filepath]').
  - URL's are opened by the default OS browser (using the default URL path with record_id or a custom URL).

#### URL path Tags

Tags can be formatted as URL or Filepath:

- URL tag formats in the GUI:
  - `www.gaiaviz.com`
  - `http://gaiaviz.com`
  - `https://gaiaviz.com`
  - `<a href="https://gaiaviz.com">GaiaViz</a>`
    - HTML tag will display ONLY 'GaiaViz' in the GUI.
    - Additional pairs of double quotes are required in the CSV tag file.
    - CSV formating examples here: [CSV Conventions](CSV-Conventions#csv-raw-text-example)

- Filepath tags need to start with **`<a href="...`** and can be absolute or relative:
  - `<a href="C:/data/GaiaViz/User/_Global_/images/map00001.jpg">map00001.jpg</a>`
  - `<a href="User/images/_Global_/map00001.jpg">map00001.jpg</a>`
- Command line arguments require the app to have additional quotes:
  - `<a href=""GaiaViz.exe" -f User/proto/proto-Example_npe.bat">Load proto-Example dataset</a>`
    - Extra set of double quotes around 'GaiaViz.exe' is MSW syntax (and required).

#### Regular Tags

All other tags (that are **NOT** formatted as a filepath nor URL):

- Will open in the browser with the default '**np_browser**' path defined in the '**globals**' table with the '**record_id**' appended, (allows for full record retrieval using a database driven website), ie:
  - `http://gaiaviz.com/docs/id.html?id=42`