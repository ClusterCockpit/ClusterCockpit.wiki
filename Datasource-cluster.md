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
4. Finally press Save changes. You should see the list of configured clusters next.
5. Now press the green edit button for the cluster just created. You should see the same form with the values you just entered.
6. Next you need to setup the metric lists for the following views:
* **list**: Metrics shown in job lists
* **view**: Metrics shown in a single job view
* **stat**: Metrics shown in the node statistics table
* **sort**: Metrics you want to use as sortable columns in job lists

## Setup metric lists

Every list must at least contain the metrics `flops_any` and `mem_bw`, where `flops_any` are accumulated flops with DP flop rates upscaled to SP flop rates.

We recommend to use the following six metrics for **list**. All metrics are for node level. Support for single core metrics will be added in a future release:
* `cpu_load`: avg load
* `mem_used`: memory capacity used
* `mem_bw`: memory bandwidth
* `flops_any`: flop rate with DP flops scaled up to SP flops
* `ib_bw`: total infiniband/omnipath bandwidth
* `lustre_bw`: total lustre filesystem bandwidth

## Add metric to metric list