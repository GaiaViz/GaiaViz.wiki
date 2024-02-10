Text Tags can be applied to any Glyph and are stored in the '**tag**' table.  The node '**table_id**' and '**record_id**' foreign keys are used to match the tag to the node (when loading tables).

You can enter tags using the '**Text Tag**' tool and save then with the scene to the '**tag**' table.

- **I** (i key) - Will toggle the tag display mode (showing the **record_id** if no tag is assigned to the node).
- **Alt+I** - Will select the '**Text Tag**' tool and open the **Tag Console** to enter a tag. You can use a pointer device ([mouse, trackpad, touchscreen,](User-Commands#mouse) [zSpace Stylus](zSpace), etc.) to edit a glyphs tag.
- **U** - Opens the OS internet browser to the tag specific page **OR** opens local file:
  - Local files are opened using the default OS app (using the OS command line 'start [URL/filepath]').
  - URL's are opened by the default OS browser (using the default URL path with record_id or a custom URL).

#### Tag format for custom URL or filepath:

- URL tag format can start with either **`<a href="...`** or **`www.`** or **`http`** or **`https`**, ie:
  - `<a href="https://gaiaviz.com">GaiaViz</a>`
  - `www.gaiaviz.com`
  - `http://gaiaviz.com`
- Filepath tags need to start with **`<a href="...`** and can be absolute or relative:
  - `<a href="C:/data/GaiaViz/User/_Global_/images/map00001.jpg">map00001.jpg</a>`
  - `<a href="User/images/_Global_/map00001.jpg">map00001.jpg</a>`
- Command line arguments require the app to have additional quotes:
  - `<a href=""GaiaViz.exe" -f User/proto/proto-Example_npe.bat">Load proto-Example dataset</a>`
    - *Note the extra set of double quotes around 'GaiaViz.exe' is required.

#### All other tags (that are **NOT** formatted as a filepath nor URL):
- Will open in the browser with the default '**np_browser**' path defined in the '**globals**' table with the '**record_id**' appended, (allows for full record retrieval using a database driven website), ie:
  - `http://gaiaviz.com/docs/id.html?id=42`