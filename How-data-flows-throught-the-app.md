Here's how data flows through the application

## CSV input

The raw CSV input from the `DataInput` component is stored as `rawData` in the Redux store. The reducer will look for the `RECEIVE_RAW_DATA` or `RECEIVE_RAW_DATA_INIT` [actions](https://github.com/alleyinteractive/simplechart/blob/master/app/constants/index.js).

## Raw data middleware

`rawDataMiddleware` acts the value of `rawData` when it's received, performing the following:

### Parsing CSV data

Inside this middleware, we use [Papa Parse](http://papaparse.com/) to transform CSV into JSON. The result is stored in Redux as `parsedData` using the `PARSE_RAW_DATA` action.

Papa Parse will also provide an error message if it cannot validate the CSV. We send this to Redux as `dataStatus` using the `PARSE_DATA_STATUS` action. The value is an object containing two keys: `status` (either `'error'` or `'success'`) and a `message` that is displayed below the text area in the data input step of the application.

### Data fields

An array of the fields, as determined by Papa Parse from the CSV header row, that gets stored in Redux as `dataFields` with the `PARSE_DATA_FIELDS` action. The order of this array is important, as it helps determine which types of charts are compatible with the available data.

### Compatible data formats

Using the parsed data and data fields array, we can determine which data formats are compatible with the data. In turn, we can surface only the chart types that conform to those data formats. For instance, given `rawData` of:

```
Animal,Population
Horses,18
Sheep,200
```

Simplechart will allow each chart type's data transformer function to determine whether the data structure is compatible with that particular chart. So in this example, the data would be compatible with the `nvd3SingleSeries` data format, but not `nvd3MultiSeries`. Therefore, chart types like `pieChart` would be available but `lineChart` would not.

Compatible data formats are stored in `transformedData` using the `TRANSFORM_DATA` action.

See [how to add a new chart type]() for additional documentation on this functionality.

## Selecting a chart type

Selecting a chart type plucks an object from the manifest in `constants/chartTypes.js`; this is sent to `chartType` in the Redux store with the `SELECT_CHART_TYPE` action.

### Chart type middleware

Once a chart type is selected, `selectChartTypeMiddleware.js` intercepts it and sends the default `chartOptions` to the Redux store with `RECEIVE_CHART_OPTIONS` or `RECEIVE_CHART_OPTIONS_INIT`. Also, the final data that will be used to render the chart is sent to `chartData` in the store by either `RECEIVE_CHART_DATA` or `RECEIVE_CHART_DATA_INIT`. The data comes from the element of `transformedData` that matches the `dataFormat` (e.g. `nvd3MultiSeries`) of the selected chart type.