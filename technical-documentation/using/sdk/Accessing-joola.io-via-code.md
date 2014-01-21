[HOME](Home) > [USING](using-joola.io) > **JOOLA.IO VIA SDK**

joola.io offers a complete SDK written in Javascript. 

## Step 1: Include/require the SDK
In order to use the SDK, you will first need to include it in either a webpage or a NodeJS package.

#### Including joola.io SDK in a Webpage
```html
<script src="/joola.io.js"></script>

<script>
  console.log('joola.io object is:', joolaio);
</script>
```

#### Using joola.io SDK from NodeJS
```js
var joolaio = require('joola.io').sdk;
console.log('joola.io object is:', joolaio);
```

## Step 2: Initialize
Before we can execute commands against the SDK, we need to initialize it.
During this process we will instruct the SDK what Security token (context) it should use. If authentication completes
 successfully, then the SDK will be immediately ready for use.

```js
joolaio.init({token: 'token-1234'}, function(err){
  if (err)
    throw err;
    
  console.log('joola.io is ready for work');
});
```

## Step 3: Use
Now that we have the SDK initialized with a security context, we can start communicating events, 
query for insight and manage the different framework aspects.

For example, let's query the system:
```js
joolaio.init({token: 'token-1234'}, function(err) {
  if (err)
    throw err;
    
  var query = {
                timeframe:'last_30_minutes',
                interval: 'second',
                realtime: true,
                dimensions: ['timestamp'],
                metrics: ['x', 'y'],
                filter: null
              };
              
  joolaio.query.fetch({query: query}, function(err, results) {
    if (err)
      throw err;
      
    console.log('Query results', results);
  });
});
```
