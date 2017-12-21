This module offers 3 different types of pie chart:
1. simplepie: a typical single-series pie chart
2. simpledonut: a single-series pie chart with a hole in the center. Some feel this makes comparison between categories more reliable.
3. multidonut: a pie chart consisting of multiple rings, each of which represents a series of data.

## Data
All three pie charts share the same basic data structure. Each category (piece of pie) is an object with a `label` and a `count` and all categories in a single series are stored in an array. For the first two pie types (simplepie and simpledonut), that fully describes the data structure. For example, the following data structure describes a single-series dataset with four categories (Accession, Breeder's Cross, Recombinant Inbred Line, and Cultivated Variety) that can be used with either simplepie or simpledonut.

```php
      var simplePieData = [
        {
          "label": "Accession",
          "count": 2390,
        },
        {
          "label": "Breeders Cross",
          "count": 567,
        },
        {
          "label": "Recombinant Inbred Line",
          "count": 115,
        },
        {
          "label": "Cultivated Variety",
          "count": 78,
        },
      ];
```

For multi-series a similar data structure is used. Each series is an object in an array with the keys `label`, which is the name of the series, and `parts`, which is an array of the same format used by `simplepie` and `simpledonut`. For example, the following dataset describes 3 series of data (allele counts for MarkerA, MarkerB and MarkerC) with each series consisting of 2-3 categories (GG, AA, AG). By combining these data into a single, multi-ring pie chart, researchers can easily see the difference in allele counts between markers.

```php
      var multiDonutData = [
        {
          "label": "MarkerA",
          "parts": [
            { "label": "GG", "count": 16 },
            { "label": "AA", "count": 10 },
            { "label": "AG", "count": 2},
          ],
        },
        {
          "label": "MarkerB",
          "parts": [
            { "label": "GG", "count": 145 },
            { "label": "AA", "count": 99 },
            { "label": "AG", "count": 19 },
          ],
        },
        {
          "label": "MarkerC",
          "parts": [
            { "label": "GG", "count": 78 },
            { "label": "AA", "count": 73 },
          ],
        },
      ];
```

These data structures are simple, yet powerful and can be easily built from a single SQL query. 
[Insert Coding Example here showing how to select data from a materialized view.]

## Customization Options
[Add a couple of paragraphs describing how options are supplied when drawing figures.]

### Single-series Pie Chart (simplepie)
The following options are supported for a simple pie chart:
 - maxRadius: the outside radius of the pie chart.
 - labelPadding: the number of pixels between the series labels and the right edge of the pie chart.
 - drawKey: whether or not to draw the key; default is "true".

[Add some examples]

### Single-series Donut Chart (simpledonut)
The following options are supported for a simple pie chart:
 - maxRadius: the outside radius of the pie chart.
 - donutWidth: the width of the donut (difference between inner and outer radius).
 - timbitRadius: the inside radius of the donut.
 - labelPadding: the number of pixels between the series labels and the right edge of the pie chart.
 - drawKey: whether or not to draw the key; default is "true".

[Add some examples]


### Multi-series Pie Chart (multidonut)
The following options are supported for a simple pie chart:
 - maxRadius: the outside radius of the pie chart.
 - donutWidth: the width of the donut (difference between inner and outer radius).
 - timbitRadius: the inside radius of the donut.
 - labelPadding: the number of pixels between the series labels and the right edge of the pie chart.
 - drawKey: whether or not to draw the key; default is "true".

[Add some examples]
