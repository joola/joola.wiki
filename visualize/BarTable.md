---

layout: doc_no_toc
title: Bar Table
description: Visualize a dimension and metric in a Bar Table. 
permalink: /docs/visualize/bartable.html

---

The example below renders a BarTable for the rounds played by user's country at `Gameplay`, our fictitious example demo.

```html
<div id="example"></div>

<script>
  joola.on('ready', function() {
    new joola.viz.BarTable({
      container: '#example',
      caption: 'Bar Table example',
      headers: true,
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
      new joola.viz.BarTable({
        container: '#example',
        caption: 'Bar Table example',
        headers: true,
        query: {
          timeframe: 'last_30_days', 
          dimensions: [{key:'browser',name:'Browser'}],
          metrics: ['visits'],
          collection: 'visits',
          sort:[['visits','DESC']]
        }
      });
    });
  });
</script>

#Usage

The modal plugin toggles your hidden content on demand, via data attributes or JavaScript. It also adds .modal-open to the <body> to override default scrolling behavior and generates a .modal-backdrop to provide a click area for dismissing shown modals when clicking outside the modal.

```js
new joola.viz.Pie(options, callback);
```

#Options

Options can be passed via data attributes or JavaScript. For data attributes, append the option name to `data-`, as in `data-caption=""`.

|  PROPERTY | TYPE  | DEFAULT  | DESCRIPTION |
|---|---|---|---|
| `container` | String | | **Required**. A valid selector for the target container |
| `caption` | String | | **Optional**. A caption for the chart |
| `chart` | Object |  | **Optional**. A Highcharts chart object |
| `legend` | Boolean | true  | **Optional**. Display a legend for the chart |
| `query` | Object |   | **Required**. The [query object](../dev/querying-data.html) |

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