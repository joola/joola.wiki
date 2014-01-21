[HOME](Home) > [USING](using-joola.io) > **JOOLA.IO VIA CODE**

joola.io offers a complete SDK written in Javascript. In order to use the SDK, you will first need to include it in 
either a webpage or a NodeJS package.

#### Including joola.io SDK in webpage
```html
<script src="/joola.io.js">

<script>
  console.log('joola.io object is:', joolaio);
</script>
```

#### Using joola.io SDK from NodeJS
```js
var joolaio = require('joola.io').sdk;
console.log('joola.io object is:', joolaio);
```