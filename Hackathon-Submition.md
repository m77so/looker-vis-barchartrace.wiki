Bar chart race is a racing bar chart. It is exciting.

Team name: **Cheese team🧀**
- Pre-recorded demo video link. 
  - [Demo video (0:14)](https://youtu.be/8wbtMO8aV80)
- Working demo link.
  - [Simple Usage](https://hack.looker.com/explore/bar-chart-race/jhu_covid_values?qid=dmJjpb7S5MCCMPZXpC4S1i&toggle=vis) 
  - [Advanced Usage](https://hack.looker.com/explore/bar-chart-race/jh_covid_values_summary?qid=1zSJkvbopvVB6EJy3l4q4l&toggle=vis)
- Source codes
  - Custom Visualization Code -> https://github.com/m77so/looker-vis-barchartrace
  - LookML Code -> https://github.com/m77so/looker-hackathome-2021-barchartrace
  - Library: [Anichart.js](https://github.com/Jannchie/anichart.js)

## Motivation
A few years ago, I made a bar chart race and it was popular with our team, so I've wanted to implement it with Looker.

## Usage
It has two usages: simple usage and row-number-based advanced usage.

### Simple
Example: [Simple Usage](https://hack.looker.com/explore/bar-chart-race/jhu_covid_values?qid=dmJjpb7S5MCCMPZXpC4S1i&toggle=vis) 

Steps:
- Set dimension column as a date column
- Pivot by labels
- Set one measure 

You can use it easily for existing tables.

![simple_table_sample](https://raw.githubusercontent.com/m77so/looker-vis-barchartrace/main/docs/img/simple_table_sample.png)

### Advanced
Example:  [Advanced Usage](https://hack.looker.com/explore/bar-chart-race/jh_covid_values_summary?qid=1zSJkvbopvVB6EJy3l4q4l&toggle=vis)

The basic approach has some problems:
- The maximum number of labels is 200 (Columns limit) 
  - I need thousands of labels.
-  It shows only 20 bars even though responses have hundreds of columns.
- Tons of results make it slower.

The advanced approach solves these problems.

Steps:
- Set dimension as a date column
- Pivot by `ROW_NUMBER() OVER(PARTITION BY date ORDER BY value DESC)`
- Set 2 or 3 measures:
  1. Value
  2. Label
  3. Icon URL (optional)



It is faster and able to use more labels, but you have to create a specific purpose table as follows:
```sql
SELECT
  date,
  province_state, --dimension and measure
  value,  --measure
  ROW_NUMBER() OVER(PARTITION BY date ORDER BY value DESC) as rn, --measure
  icon_url --measure
```

![advanced_table_sample](https://raw.githubusercontent.com/m77so/looker-vis-barchartrace/main/docs/img/advanced_table_sample.png)


## Future tasks
- Support base64 encoded images
- Support date_week, date_month



