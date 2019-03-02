It is assumed you are in the default view of the JobMonitoring app.

The first step is to add a cluster to your setup:
1. Press on the Settings entry in the top menu. You should see the Configuration view now.
2. Press the + button besides the Clusters entry (lowest item) in the left sidebar. You should see the Create Cluster form now.
3. A Cluster in ClusterCockpit is a collection of homogeneous nodes. Fill out the following form fields:
* **Name**: The name of your cluster (string without spaces)
* **Cores per node**: How many cores per node are in one node. This value is used to calculate coreHours statistics.
* **Flop rate scalar**: Node level flop rate for scalar non-simd code. Needed for roofline plots.
* **Flop rate simd**: Node level flop rate for vectorized simd code. Needed for roofline plots.
* **Memory bandwidth**: Node level maximum memory bandwidth. Needed for roofline plots.
* **Node list**: You can upload a file to import the node list for your cluster. Supported is the output of `pbsnodes -a` for systems using a pbs based scheduler or 