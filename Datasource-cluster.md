It is assumed you are in the default view of the JobMonitoring app.

## Add cluster

The first step is to add a cluster to your setup:
1. Press on the Settings entry in the top menu. You should see the Configuration view now.
2. Press the + button besides the Clusters entry (lowest item) in the left sidebar. You should see the Create Cluster form now.
3. A Cluster in ClusterCockpit is a collection of homogeneous nodes. Fill out the following form fields:
* **Name**: The name of your cluster (string without spaces)
* **Cores per node**: How many cores per node are in one node (integer). This value is used to calculate coreHours statistics.
* **Flop rate scalar**: Node level flop rate for scalar non-simd code (integer, Unit GF/s). Needed for roofline plots.
* **Flop rate simd**: Node level flop rate for vectorized simd code (integer, Unit GF/s). Needed for roofline plots.
* **Memory bandwidth**: Node level maximum memory bandwidth (integer, Unit GB/s). Needed for roofline plots.
* **Node list**: You can upload a file to import the node list for your cluster. Supported is the output of `pbsnodes -a` for systems using a pbs based scheduler or `sinfo -N -l` for slurm based systems. Pipe the output of those commands into a file and upload the text file.
4. Finally press _Save changes_. You should see the list of configured clusters next.
5. Now press the green edit button for the cluster just created. You should see the same form with the values you just entered.
6. Next you need to setup the metric lists for the following views:
* **list**: Metrics shown in job lists
* **view**: Metrics shown in a single job view
* **stat**: Metrics shown in the node statistics table
* **sort**: Metrics you want to use as sortable columns in job lists

## Setup metric lists

Every list **must** at least contain the metrics `flops_any` and `mem_bw`, where `flops_any` are accumulated flops with DP flop rates upscaled to SP flop rates.

We recommend to use the following six metrics for **list**. All metrics are for node level. Support for single core metrics will be added in a future release:
* `cpu_load`: avg load
* `mem_used`: memory capacity used
* `mem_bw`: memory bandwidth
* `flops_any`: flop rate with DP flops scaled up to SP flops
* `ib_bw`: total infiniband/omnipath bandwidth
* `lustre_bw`: total lustre filesystem bandwidth

## Add metric to metric list

To add a metric to a list you need to:

1. Press the _Add new entry_ button below list.
2. Fill out all form fields:
* **Position**: At which position should the metric be displayed within the list
* **Slot**: (deprecated) Slot in MySQL metric table. Will be removed in future release. Enter 0 if using InfluxDB as metric backend.
* **Measurement**: The measurement in which the metric is stored in InfluxDB. (string)
* **Name**: The name of the metric. This has to be the field name of the metric in InfluxDB. (string)
* **Unit**: The unit as string. Used in plot axis labels. (string)
* **Scale**: A scaling factor if the metric is stored in another unit. (float)
* **Peak**: Highest value possible for this metric. (float)
* **Normal**: Threshold indicating that a value above it is regarded as good. (float)
* **Caution**: Threshold indicating that a value below is regarded as acceptable but not good. (float)
* **Alert**: Threshold indicating that a value below is regarded as not acceptable. (float)
3. Press the green _Append_ button.
4. When finished with editing the metric lists you have to upload the changes to the server by pressing the green _Save changes_ button at the top. **Otherwise your changes will be lost!** 

The threshold values (peak, normal, caution and alert) are used for the severity calculation, automated tagging scripts and background coloring of plots (yellow for job avg value below caution and red for job avg value below alert).

