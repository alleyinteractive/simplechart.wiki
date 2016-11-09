There are two components to each chart type in Simplechart: the React component and a data transformer function.

## Data transformer
The data transformer function ingests the data and fields as they were originally parsed from the CSV input and attempts to transform the input into the format required for a particular chart type.

For example, given the CSV input:

```
fruit,tastiness
apples,4.234
bananas,3.466
```

Using [Papa Parse](http://papaparse.com/), that CSV input gets parsed to the following:

```
[
  {
    fruit: "apples",
    tastiness: "4.234"
  },
  {
    fruit: "bananas",
    tastiness: "3.466"
  }
]

['fruit', 'tastiness']
```

In the parsed output, the order of the fields in the array is meaningful and significant, as the JavaScript objects in the data array are unordered key-value pairs.

The parsed version of the CSV input is then passed to the data transformer. 

The data transformer will return one of two things

- A data structure compatible with your chart type.
- `False`, in the case that the data is not compatible with your chart type.

As an example, based on the CSV input above, the `PieChart` data transformer would output:

```[
  {
    label: "apples",
    value: 4.234
  },
  {
    label: "bananas",
    value: 3.466
  }
]
```

Note that the transformer has changed the keys to `label` and `value`, and the values from strings to numbers.

## React component
TK