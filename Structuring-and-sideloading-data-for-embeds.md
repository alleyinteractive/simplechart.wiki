The data structure used by Simplechart is identical no matter the method of loading.

The method used in [Simplechart for WordPress](https://github.com/alleyinteractive/wordpress-simplechart) consists of identifying a URL for the data in the containing element's `data-url` attribute, but as mentioned in [the CMS integration guide](), this can be substituted for a value-less `data-var` attribute that indicates the data will be loaded through synchronous or asynchronous JavaScript.

Each of these methods uses the same general structure. The key difference is that if you are loading from a URL, Simplechart will expect stringified JSON, whereas you would otherwise be using a standard JSON object.

## Data structure expected at data URL when using `data-url` attribute
Simplechart expects that the URL will be a JSON object containing a top-level `data` attribute with three child nodes. Each of the child nodes will contain the data as passed back from the Simplechart app, e.g. in string form. Simplechart also expects that a top-level `success` attribute will be `true` to signal a successful response.

### Structure
```
{
	"success": true,
	"data" : {
		"data": "Simplechart data as a string",
		"options": "Simplechart options as a string",
		"metadata": "Simplechart metadata as a string"
	}
}
```

### Example
```
{
	"success": true,
	"data": {
		"data": "[{\"label\":\"Monday\",\"value\":0,\"series\":0},{\"label\":\"Tuesday\",\"value\":1,\"series\":0},{\"label\":\"Wednesday\",\"value\":4,\"series\":0},{\"label\":\"Thursday\",\"value\":3,\"series\":0},{\"label\":\"Friday\",\"value\":2,\"series\":0}]",
		"options":"{\"color\":[\"#1f77b4\",\"#aec7e8\",\"#ff7f0e\",\"#ffbb78\",\"#2ca02c\",\"#98df8a\",\"#d62728\",\"#ff9896\",\"#9467bd\",\"#c5b0d5\",\"#8c564b\",\"#c49c94\",\"#e377c2\",\"#f7b6d2\",\"#7f7f7f\",\"#c7c7c7\",\"#bcbd22\",\"#dbdb8d\",\"#17becf\",\"#9edae5\"],\"type\":\"discreteBarChart\",\"height\":400,\"showLegend\":false,\"showLabels\":false}",
		"metadata":"{\"title\":\"Bugs squashed by day\",\"caption\":\"\",\"credit\":\"\"}"
	}
}
```

## Loading data synchronously
Data can be loaded through the JavaScript global `_SimplechartWidgetData`, using the widget's `id` as the key, so long as the data has been added _prior_ to loading `widget.js`. If you need to update the data more than once, you will need to use the asynchronous method described below.

Here is example JavaScript that would populate the global for a chart with `id="demo"`.

```
var _SimplechartWidgetData = _SimplechartWidgetData || {};
_SimplechartWidgetData['demo'] = {
  data: [
    {
      label: "One",
      value: 29.7
    },
    {
      label: "Two",
      value: 0
    },
    {
      label: "Three",
      value: 32.8
    },
    {
      label: "Four",
      value: 196.4
    }
  ],
  options: {
    type: "pieChart",
    height: 250,
    donut: false,
  },
  metadata: {
    title: "My awesome example chart"
  }
}

```

## Loading data synchronously
Charts may be updated at any time by dispatching a `widgetData` event to the containing element. Data should be stored in structure described above within `evt.detail`.

### Loading all data
Let's say that you had a widget with `id="demo"` that you needed to populate and show based on some interaction with some button, e.g. `#myButton`.

If `evt.detail` contains `data`, `options`, _and_ `metadata`, the entire chart will be built or rebuilt.

```
<script>
  document.getElementById('myButton').addEventListener('click', function(evt) {
    var widgetUpdate = new CustomEvent('widgetData', {
      detail: {
        data: [
          {
            label: "One",
            value: 29.7
          },
          {
            label: "Two",
            value: 0
          },
          {
            label: "Three",
            value: 32.8
          },
          {
            label: "Four",
            value: 196.4
          }
        ],
        options: {
          type: "pieChart",
          height: 250,
          donut: false,
        },
        metadata: {
          title: "My awesome example chart"
        }
      }
    });
    document.getElementById('demo').dispatchEvent(widgetUpdate);
  });
</script>
```

### Updating data, options, or metadata

A similar approach can be used to update an already-rendered Simplechart.

If `evt.detail.data` is updated, the data on the chart will be replaced in whole with the new data.

`evt.detail.options` and `evt.detail.metadata` work differently – updates to these attributes will be shallow-meged into the chart's existing options and metadata.

For example, if we wanted to convert the chart created just above into a bar chart on click of some button `#myButton`, we could add the following snippet:

```
<script>
  document.getElementById('myButton').addEventListener('click', function(evt) {
    var widgetUpdate = new CustomEvent('widgetData', {
      detail: {
          options: {
          type: "discreteBarChart"
        }
      }
    });
    document.getElementById('demo').dispatchEvent(widgetUpdate);
  });
</script>
```