---

layout: doc_no_toc
title: Metric Box
description: Visualize a metric. 
permalink: /docs/visualize/metricbox.html

---

The example below renders a Metric Box for the rounds played by users at `Gameplay`, our fictitious example demo.

```html
<div id="example"></div>

<script>
  joola.on('ready', function() {
    new joola.viz.Metric({
      container: '#example',
      caption: 'Metric box example',
      query: {
        timeframe: 'last_30_days', 
        interval: 'day', 
        dimensions: [],
        metrics: ['rounds.played'],
        collection: 'Gameplay'
      }
    });
  });
</script>
```

<div class="row">
    <div class="col-md-6">
        <div id="example"></div>
    </div>
    <div class="col-md-6">
        <div id="example2"></div>
    </div>
</div>
<script>
  $().ready(function(){
    joola.on('ready', function() {
      new joola.viz.Metric({
        container: '#example',
        caption: 'Metric box example',
        query: {
          timeframe: 'last_30_days', 
          dimensions: [],
          metrics: ['visits'],
          collection: 'visits'
        }
      });
      
      new joola.viz.Metric({
        container: '#example2',
        caption: 'Metric box example (w/ compare)',
        query: [{
          timeframe: 'last_2_days', 
          dimensions: [],
          metrics: ['visits'],
          collection: 'visits',
          type: 'compare'
        },{
          timeframe: 'last_1_days', 
          dimensions: [],
          metrics: ['visits'],
          collection: 'visits'
        }]
      });
    });
  });
</script>

#Usage

The Metric visualization display a metric.

```js
new joola.viz.Metric(options, callback);
```

#Options

Options are passed via JavaScript.

|  PROPERTY | TYPE  | DEFAULT  | DESCRIPTION |
|---|---|---|---|
| `container` | String | | **Required**. A valid selector for the target container. |
| `caption` | String | | **Optional**. A caption for the metric. |
| `query` | Object |   | **Required**. The [query object](../dev/querying-data.html). |

#Callback

The `callback` function receives two parameters:

- `err` includes an *err* object detailing the exception and its stack.
- `ref` reference to the visualization object itself.

#Events

The `Metric` class exposes a few events for hooking into its functionality.

|  EVENT | DESCRIPTION |
|---|---|
| `metric.init.start` | Fired when the Metric starts loading |
| `metric.init.finish` | Fired when the Metric finishes loading |

#HTML Template

```html
<div class="jio metricbox">
  <div class="value"></div>
  <div class="summary" style="display:none;">
    <span class="base"></span>
    <span class="sep">vs.</span>
    <span class="compare"></span>
  </div>
  <div class="caption"></div>
</div>
```