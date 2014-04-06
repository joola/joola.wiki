[HOME](Home) > [TECHNICAL DOCUMENTATION](technical-documentation) > [ARCHITECTURE](architecture) > **COMMON**

As a framework, joola.io addresses many runtime issues, some are common and shared between the different framework sub-systems.
For example, several systems need to access mongo, so we have a common module to deal with mongo connections and actions.

All of these `common` modules can be found under `lib/common` with `index.js` acting as the main common library which can be accessed via <code><a href="lib\common\index (jsdoc)">joola.common</a></code>.

## Frequently Used Functions

##### joola.common.uuid()
Generates a random unique identifier, used throughout the framework when a new id needs to be generated.
```js
//generate a unique identifier;
var uuid = joola.common.uuid();
```

##### joola.common.hash(string)
Generates a hash based on the provided string, great for compiling keys.
```js
//generate a unique identifier;
var hash = joola.common.hash('string to hash');
```

## A Word About Modifiers
Modifying Javascript's Object/Date/String and other prototypes is BAD and should be avoided.

That said, we still use a few modifiers for several reasons:
- To create seamless conformity throughout the framework, for example Date.format()
- To override default JavaScript behavior for different reasons. For example, we override JSON.parse/stringify in order capture event loop blocks due to the synchrnoies nature of these calls.

In the long run, all of these modifiers will go away and be replaced with task/class specific functions.

## Common Modules
Below is a complete list of `common` modules:



 <code><a href="lib\common\benchmark (jsdoc)">benchmark</a></code>  <code><a href="lib\common\cli (jsdoc)">cli</a></code>  <code><a href="lib\common\config (jsdoc)">config</a></code>  <code><a href="lib\common\domain (jsdoc)">domain</a></code>  <code><a href="lib\common\events (jsdoc)">events</a></code>  <code><a href="lib\common\geoip (jsdoc)">geoip</a></code>  <code><a href="lib\common\globals (jsdoc)">globals</a></code>  <code><a href="lib\common\index (jsdoc)">index</a></code> 

 <code><a href="lib\common\logger (jsdoc)">logger</a></code>  <code><a href="lib\common\memory (jsdoc)">memory</a></code>  <code><a href="lib\common\modifiers (jsdoc)">modifiers</a></code>  <code><a href="lib\common\mongo (jsdoc)">mongo</a></code>  <code><a href="lib\common\redis (jsdoc)">redis</a></code>  <code><a href="lib\common\repl (jsdoc)">repl</a></code>  <code><a href="lib\common\state (jsdoc)">state</a></code>  <code><a href="lib\common\watchers (jsdoc)">watchers</a></code> 

