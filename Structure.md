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
    <td>env.js</td>
    <td>Global environment definition</td>
  </tr>
  <tr>
    <td>basic.js</td>
    <td>Basic definition (globals, gameController and menu definition)</td>
  </tr>
  <tr>
    <td>menu.js</td>
    <td>Menu structure</td>
  </tr>
  <tr>
    <td>gameStorage.js</td>
    <td>Storage Controller (currently unused)</td>
  </tr>
  <tr>
    <td>findFileEntry.js</td>
    <td>Returns the Container entry point for the linux and windows executables</td>
  </tr>
  <tr>
    <td>imageLink.js</td>
    <td>Image database definition</td>
  </tr>
  <tr>
    <td>drop.js</td>
    <td>Handles drop events, grab the gamedata and store them</td>
  </tr>
  <tr>
    <td>statusList.js</td>
    <td>Generate a html status list based on the stored data</td>
  </tr>
  <tr>
    <td>versioner.js</td>
    <td>Generate a html versions selection based on the stored data</td>
  </tr>
  <tr>
    <td>itemViewer.js</td>
    <td>Generate a html item table based on the selected version and the stored data</td>
  </tr>
</table>