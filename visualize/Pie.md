---

layout: doc_no_toc
title: Pie Chart
description: Visualize a metric on a Pie chart according to a dimension. 
permalink: /docs/visualize/pie.html

---

The example below renders a Pie chart for the rounds played by the user's country at `Gameplay`, our fictitious example demo.

```html
<div id="example"></div>

<script>
  joola.on('ready', function() {
    new joola.viz.Pie({
      container: '#example',
      caption: 'Pie chart example',
      limit: 5,
      query: {
        timeframe: 'last_30_days', 
        interval: 'day', 
        dimensions: ['user.country'],
        metrics: ['rounds.played'],
        collection: 'Gameplay'
      }
    });
  });
</script>
```

<div id="example"></div>

<script>
  $().ready(function(){
    joola.on('ready', function() {
    $('#example').Pie({
        caption: 'Pie chart example',
        limit: 5,
        query: {
          timeframe: 'last_30_days', 
          dimensions: ['browser'],
          metrics: ['visits'],
          collection: 'visits'
        }
      });
    });
  });
</script>

#Usage

The Pie visualization display a metric grouped by a dimension.

```js
new joola.viz.Pie(options, callback);
```

#Options

Options are passed via JavaScript.

|  PROPERTY | TYPE  | DEFAULT  | DESCRIPTION |
|---|---|---|---|
| `container` | String | | **Required**. A valid selector for the target container |
| `caption` | String | | **Optional**. A caption for the chart |
| `chart` | Object |  | **Optional**. A Highcharts chart object |
| `legend` | Boolean | true  | **Optional**. Display a legend for the chart |
| `query` | Object |   | **Required**. The [query object](../dev/querying-data.html) |


#Callback

The `callback` function receives two parameters:

- `err` includes an *err* object detailing the exception and its stack.
- `ref` reference to the visualization object itself.


#Events

The `Pie` class exposes a few events for hooking into its functionality.

|  EVENT | DESCRIPTION |
|---|---|
| `pie.init.start` | Fired when the Pie starts loading |
| `pie.init.finish` | Fired when the Pie finishes loading |

#HTML Template

```html
<div class="jio-pie-caption"></div>
<div class="jio-pie-chart"></div>
```