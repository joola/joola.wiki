---

layout: doc_no_toc
title: Timeline
description: Visualize a metric on a time series line-chart.
permalink: /docs/visualize/timeline.html

---

The example below renders a 30-day timeline, day by day for the rounds played at Gameplay, our fictitious online gaming business.

```html
<div id="example"></div>

<script>
  joola.on('ready', function() {
    new joola.viz.Timeline({
      container: '#example',
      query: {
        timeframe: 'last_30_days', 
        interval: 'day', 
        dimensions: ['timestamp'],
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
      new joola.viz.Timeline({
        container: '#example',
        query: {
          timeframe: 'last_30_days', 
          interval: 'day', 
          dimensions: ['timestamp'],
          metrics: ['visits'],
          collection: 'visits'
        }
      });
    });
  });
</script>

#Options

Options can be passed via data attributes or JavaScript. For data attributes, append the option name to `data-`, as in `data-caption=""`.

|  PROPERTY | TYPE  | DEFAULT  | DESCRIPTION |
|---|---|---|---|
| `container` | String | | **Required**. A valid selector for the target container |
| `caption` | String | | **Optional**. A caption for the chart |
| `chart` | Object |  | **Optional**. A Highcharts chart object |
| `legend` | Boolean | true  | **Optional**. Display a legend for the chart |
| `query` | Object |   | **Required**. The [query object](../dev/querying-data.html) |
| `pickers` | Object |  | **Optional**. Holds reference to pickers |
| `pickers.main` | Object | | Holds reference to the main picker |
| `pickers.main.enabled` | Boolean | false | **Optional**. Show main metric picker |
| `pickers.secondary` | Object | | Holds reference to the secondary picker |
| `pickers.secondary.enabled` | Boolean | false | **Optional**. Show secondary metric picker |

#Events

The `Timeline` class exposes a few events for hooking into its functionality.

|  EVENT | DESCRIPTION |
|---|---|
| `timeline.init.start` | Fired when the Timeline starts loading |
| `timeline.init.finish` | Fired when the Timeline finishes loading |

```js
joola.events.on('timeline.init.finish', function() {
	console.log('Timeline finished loading'); 
}
                
//OR
                
$('#example').Timeline({
  query: {
  	... 
  }
}, function(err, ref) {
  ref.on('timeline.init.finish', function() {
    console.log('Timeline finished loading'); 
  });
});
```

#HTML Template

The following HTML is injected into the container and used for initial drawing.
>
Please note that during its load the visualization will inject additional HTML based on your options and settings.

```html
<div class="jio timeline caption"></div>
	<div class="jio timeline chartwrapper">
	<div class="jio timeline controls">
		<div class="jio timeline primary-metric-picker"></div>
  	<div class="jio timeline secondary-metric-picker"></div>
  </div>
  <div class="jio timeline thechart" style="width:100%;margin:0 auto"></div>
</div> 
```