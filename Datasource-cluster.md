ClusterCockpit uses a file based job archive. The cluster configuration is part of this job archive.
It includes the metrics used for every cluster as well as the filter UI ranges.
The job archive is located at `./var/job-archive`. Create directories named after your clusters.
Within each of those cluster directories create a file named `cluster.json` including the following information (this is on the example of our emmy cluster):
``` json
{
    "clusterID": "emmy",
    "processorType": "Intel IvyBridge",
    "socketsPerNode": 2,
    "coresPerSocket": 10,
    "threadsPerCore": 2,
    "flopRateScalar": 44,
    "flopRateSimd": 704,
    "memoryBandwidth": 80,
    "metricConfig" : [
        {
            "name": "cpu_load",
            "unit": "load",
            "sampletime": 60,
            "peak": 40,
            "normal": 20,
            "caution": 15,
            "alert": 10,
            "measurement": "data"
        },
        {
            "name": "mem_used",
            "unit": "GB",
            "sampletime": 60,
            "peak": 64,
            "normal": 20,
            "caution": 40,
            "alert": 55,
            "measurement": "data"
        },
        {
            "name": "flops_any",
            "unit": "GF/s",
            "sampletime": 60,
            "peak": 704,
            "normal": 100,
            "caution": 20,
            "alert": 2,
            "measurement": "data"
        },
        {
            "name": "flops_sp",
            "unit": "GF/s",
            "sampletime": 60,
            "peak": 704,
            "normal": 100,
            "caution": 20,
            "alert": 2,
            "measurement": "data"
        },
       {
            "name": "flops_dp",
            "unit": "GF/s",
            "sampletime": 60,
            "peak": 350,
            "normal": 50,
            "caution": 10,
            "alert": 2,
            "measurement": "data"
        },
        {
            "name": "mem_bw",
            "unit": "GB/s",
            "sampletime": 60,
            "peak": 80,
            "normal": 30,
            "caution": 10,
            "alert": 5,
            "measurement": "data"
        },
        {
            "name": "clock",
            "unit": "MHz",
            "sampletime": 60,
            "peak": 80,
            "normal": 30,
            "caution": 10,
            "alert": 5,
            "measurement": "data"
        },
       {
            "name": "net_bw",
            "unit": "GB/s",
            "sampletime": 60,
            "peak": 40,
            "normal": 20,
            "caution": 15,
            "alert": 10,
            "measurement": "data"
        },
        {
            "name": "file_bw",
            "unit": "GB/s",
            "sampletime": 60,
            "peak": 40,
            "normal": 20,
            "caution": 15,
            "alert": 10,
            "measurement": "data"
        }
  ],
  "filterRanges": {
     "numNodes": { "from": 1, "to": 32 },
     "duration": { "from": 0, "to": 172800 },
     "startTime": { "from": "2010-01-01T00:00:00Z", "to": null }
  }
}
```

At a bare minimum the following metrics should be available:
* `flops_any`: This is a flop rate metric with DP flops scaled up to SP flops
* `mem_bw`: Main memory bandwidth
* `cpu_load`: The load on the node
* `net_bw`: Some metric for your main communication network
* `file_bw`: Some metric for parallel file IO

Explanation of the metric attributes:
* `name`: The metric must be accessible in your metric store (e.g. InfluxDB) under this label
* `unit`: The unit of your metric. Scale your metrics to a unit that is suitable for display
* `sampletime`: The frequency at which the metric is measured and stored
* `peak`: Threshold for the peak value of this metric on this system
* `normal`: Threshold for a value that is regarded as average of this metric among various applications on this system
* `caution`: Threshold for a value of this metric that requires attention on this system
* `alert`: Threshold for a value of this metric that is very low (or high) and indicates a pathological behaviour of a job on this system
* `measurement`:  Configuration of the InfluxDB measurement where this metric is stored. Specific to InfluxDB metric backend.

You may add more attributes required in your specific metric backend.

Adjust the filter ranges to numbers that are applicable for your cluster. Note that this only affects the sliders, of course larger numbers can still be entered. 
