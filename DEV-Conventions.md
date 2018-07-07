## Standard workflow

The workflow within ClusterCockpit is to:

1. Either search for one specific job or an array of jobs matching a job search
2. Check the Job cache and if necessary get the profiling data as well as statistic aggregates
3. Depending on the workflow mode generate the plot jsons (e.g. for Plotly)
3. After this step the Job objects contain all data required for further processing

## Workflow modes

Workflow modes distinguish different workflows in the JobCache Service. They usually also map to corresponding metric lists.

Currently the following modes are used:

* ```view```: Get required data and build plots for single job view.
* ```list```: Get required data and build plots for job lists.
* ```data```: Only prepare raw data for metrics, do not build plot jsons. Used for analysis or job exports.

## Job cache

ClusterCockpit uses transparent caching for job profiling data. If a job has caching data available it is used otherwise the data is fetched and processed on demand.

The cache stores the metric timeseries data in multiple variants: Either different resolutions (e.g. downscaled for job lists and full resolution for single job views) or statistics as percentiles or min/max/avg for the node data. Moreover aggregate job statistics are cached on a per node base.

## Metric lists

Metric lists are defined for every cluster. A metric list is a subset of all available metrics. It may correspond to a workflow mode or be used for additional functionality.

Currently the following list names are used:

* ```view```: Metrics shown in a single job view
* ```list```: Metrics shown in job lists
* ```stat```: Metrics for which aggregate statistics is build. Used e.g. for sorting jobs or sortable node tables.