# Introduction

A central aspect of a performance monitoring tool is which metrics are suitable to judge and classify the performance of a code. A monitoring tool should enable to

* Identify pathological or poorly running jobs
* Provide metrics about the quantitative efficiency of a job
* Give pointers for a performance analyst or code developer on further optimisation activities

Performance metrics are quantifying resource utilisation or simply represent events.

# Metrics

The elementary metrics always required represent the resource utilisation of a job. They can be categorized as follow:

*  **Instruction throughput**: Either general instruction throughput or flop rate.
*  **Memory Bandwidth**: Utilization of memory interfaces
*  **Network Utilization**: Utilization of Network interfaces (Events/s and MB/s)
*  **File IO**: Parallel file IO (Events/s and MB/s)

