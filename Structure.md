# Main folder #

<table>
  <tr>
    <th>Element</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>app</td>
    <td>Contains the app data</td>
  </tr>
  <tr>
    <td>build</td>
    <td>Required build data</td>
  </tr>
  <tr>
    <td>dist</td>
    <td>App Distribution</td>
  </tr>
</table>

# app/ #

<table>
  <tr>
    <th>Element</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>assets</td>
    <td>Graphics and colorsets</td>
  </tr>
  <tr>
    <td>elements</td>
    <td>Content for the menu</td>
  </tr>
  <tr>
    <td>js</td>
    <td>App Logic</td>
  </tr>
  <tr>
    <td>lang</td>
    <td>Language files (currently unused)</td>
  </tr>
  <tr>
    <td>lib</td>
    <td>included js libs</td>
  </tr>
  <tr>
    <td>index.html</td>
    <td>Main window structure</td>
  </tr>
  <tr>
    <td>main.js</td>
    <td>Tool init and window creation</td>
  </tr>
</table>

# app/assets/ #

<table>
  <tr>
    <th>Element</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>basic.css</td>
    <td>Basic css (structure only, no color information)</td>
  </tr>
  <tr>
    <td>theme</td>
    <td>Contains all colorsets (color only, no structure information)</td>
  </tr>
</table>

# app/js/ #

<table>
  <tr>
    <th>Element</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>general</td>
    <td>General definitions (used in all modules)</td>
  </tr>
</table>

Module specific:

-   Items
-   Savegames
-   Settings
-   Status

# app/js/general/ #

<table>
  <tr>
    <th>Element</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>basic</td>
    <td>Main definitions</td>
  </tr>
  <tr>
    <td>controller</td>
    <td>Definitions for global Controller</td>
  </tr>
  <tr>
    <td>events</td>
    <td>Definitions for global Events</td>
  </tr>
  <tr>
    <td>service</td>
    <td>Global service functions</td>
  </tr>
  <tr>
    <td>struct</td>
    <td>Function and class objects for struct creation</td>
  </tr>
</table>

# app/js/general/basic/ #

<table>
  <tr>
    <th>Element</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>env.js</td>
    <td>Global environment definition</td>
  </tr>
  <tr>
    <td>basic.js</td>
    <td>Basic definition (globals, gameController and menu definition)</td>
  </tr>
</table>

# app/js/general/controller/ #

<table>
  <tr>
    <th>Element</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>game.js</td>
    <td>Game data Controller (managed storage for game data; doesn't contain media data)</td>
  </tr>
  <tr>
    <td>image.js</td>
    <td>Image Controller (managed storage for media data)</td>
  </tr>
  <tr>
    <td>lang.js</td>
    <td>Language Controller (managed storage for language data)</td>
  </tr>
  <tr>
    <td>memory.js</td>
    <td>Memory Controller (managed storage for module specific data)</td>
  </tr>
  <tr>
    <td>menu.js</td>
    <td>Menu Controller (menu logic and storage)</td>
  </tr>
  <tr>
    <td>storage.js</td>
    <td>Game storage Controller (controller for unpacked and parsed gamedata; unused)</td>
  </tr>
</table>

# app/js/general/events/ #

<table>
  <tr>
    <th>Element</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>drop.js</td>
    <td>Handles drop events, gamedata grabber requests</td>
  </tr>
</table>

# app/js/general/events/ #

<table>
  <tr>
    <th>Element</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>containerBeginExec.js</td>
    <td>Returns the begin for the zip-Container (linux and windows executables)</td>
  </tr>
  <tr>
    <td>gameGrabber.js</td>
    <td>Grabs the gamedata</td>
  </tr>
</table>

# app/js/general/events/ #

<table>
  <tr>
    <th>Element</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>menu.js</td>
    <td>Generates the menu</td>
  </tr>
  <tr>
    <td>version.js</td>
    <td>Generates the versions selection</td>
  </tr>
</table>