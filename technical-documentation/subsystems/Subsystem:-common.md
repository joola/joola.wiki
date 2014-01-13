As a framework, joola.io addresses many runtime issues, some are common and shared between the different framework sub-systems.
For example, several systems need to access mongo, so we have a common module to deal with mongo connections and actions.

All of these `common` modules can be found under `lib/common` with `index.js` acting as the main common library which can be accessed via <code><a href="lib\common\index (jsdoc)">joola.common</a></code>.

## Common Modules
Below is a complete list of `common` modules:


<code><a href="lib\common\benchmark (jsdoc)">benchmark</a></code><code><a href="lib\common\cli (jsdoc)">cli</a></code><code><a href="lib\common\config (jsdoc)">config</a></code><code><a href="lib\common\domain (jsdoc)">domain</a></code><code><a href="lib\common\events (jsdoc)">events</a></code><code><a href="lib\common\geoip (jsdoc)">geoip</a></code><code><a href="lib\common\globals (jsdoc)">globals</a></code><code><a href="lib\common\index (jsdoc)">index</a></code>

<code><a href="lib\common\logger (jsdoc)">logger</a></code><code><a href="lib\common\memory (jsdoc)">memory</a></code><code><a href="lib\common\modifiers (jsdoc)">modifiers</a></code><code><a href="lib\common\mongo (jsdoc)">mongo</a></code><code><a href="lib\common\redis (jsdoc)">redis</a></code><code><a href="lib\common\repl (jsdoc)">repl</a></code><code><a href="lib\common\state (jsdoc)">state</a></code><code><a href="lib\common\stats (jsdoc)">stats</a></code>

<code><a href="lib\common\watchers (jsdoc)">watchers</a></code>