# Main #

<table>
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Definition location</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>app & BrowserWindow</td>
    <td>const</td>
    <td>main.js</td>
    <td>electron lib</td>
  </tr>
</table>

All other main.js requirements are unused but defined to throw an error if they don't exist.

# Libs #

<table>
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Definition location</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>window.$ & window.jQuery</td>
    <td>--</td>
    <td>index.html</td>
    <td>jquery</td>
  </tr>
  <tr>
    <td>crypto</td>
    <td>const</td>
    <td>index.html</td>
    <td>crypto lib</td>
  </tr>
  <tr>
    <td>fs</td>
    <td>const</td>
    <td>index.html</td>
    <td>fs lib</td>
  </tr>
  <tr>
    <td>stream</td>
    <td>const</td>
    <td>index.html</td>
    <td>stream lib</td>
  </tr>
  <tr>
    <td>util</td>
    <td>const</td>
    <td>index.html</td>
    <td>util lib</td>
  </tr>
  <tr>
    <td>unzip</td>
    <td>const</td>
    <td>index.html</td>
    <td>unzip2 lib</td>
  </tr>
  <tr>
    <td>lwip</td>
    <td>const</td>
    <td>index.html</td>
    <td>lwip lib</td>
  </tr>
</table>

# Tool #

<table>
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Definition location</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>envName</td>
    <td>const</td>
    <td>env.js</td>
    <td>Tool name (used for path definitions)</td>
  </tr>
  <tr>
    <td>envVersion</td>
    <td>const</td>
    <td>env.js</td>
    <td>Version string</td>
  </tr>
  <tr>
    <td>envBuild</td>
    <td>const</td>
    <td>env.js</td>
    <td>Build number</td>
  </tr>
  <tr>
    <td>globalMenu</td>
    <td>var</td>
    <td>basic.js</td>
    <td>Menu controller. Contains all menu entries and the menu logic</td>
  </tr>
  <tr>
    <td>gameData</td>
    <td>var</td>
    <td>basic.js</td>
    <td>Game Controller. Contains all game Data (not included: media)</td>
  </tr>
  <tr>
    <td>imageData</td>
    <td>var</td>
    <td>basic.js</td>
    <td>Image Controller. Contains all media Data</td>
  </tr>
  <tr>
    <td>moduleMemory</td>
    <td>var</td>
    <td>basic.js</td>
    <td>Contains stored data from all modules (e.g. selected version in module items)</td>
  </tr>
</table>