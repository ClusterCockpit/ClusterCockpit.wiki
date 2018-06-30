# Introduction

A central aspect of a performance monitoring tool is which metrics are suitable to judge and classify the performance of a code. A monitoring tool should enable to

* Identify pathological or poorly running jobs
* Provide metrics about the quantitative efficiency of a job
* Give pointers for a performance analyst or code developer for further steps

Performance metrics are quantifying resource utilisation or simply represent events. In the follwoing we will denote the data source of an event ot metric as HPM for hardware performance monitoring and KFS for kernel file system.

# Metrics

The elementary metrics always required represent the resource utilisation of a job. They can be categorized as follow:

*  **Instruction throughput**: Either general instruction throughput or flop rate.
*  **Memory Bandwidth**: Utilization of memory interfaces
*  **Network Utilization**: Utilization of Network interfaces (Events/s and MB/s)
*  **File IO**: Parallel file IO (Events/s and MB/s)

## Basic metric list



### `cpu_load`

**Description**:

**Pitfalls**:

**Data source**: `KFS`

### `mem_used`

**Description**:

**Pitfalls**:

**Data source**:

### `mem_bw`

**Description**:

**Pitfalls**:

**Data source**:

### `flops_any`

**Description**:

**Pitfalls**:

**Data source**:

### `network_bw`

**Description**:

**Pitfalls**:

**Data source**:

### `fileIO_bw`

**Description**:

**Pitfalls**:

**Data source**:


## Extended metric list

### `cpi_avg`

**Description**:
Cycles per instruction (CPI) is a derived metric computed from the HPM events `core cycles`/`total instructions`. CPI indicates how well a processor core executes instructions and is a metric for the efficiency of instruction level parallelism (ILP).

**Pitfalls**:
Care must be taken to deal with inactive cores. It is important to document which cycle counter was used as the core may overclock, which is not reflected in some counters. Only makes really sense on a per core basis. For averages only cores executing instructions are taken into account.

**Data source**: `HPM`
Any LIKWID performance group.

### `total_power`

**Description**:

**Pitfalls**:

**Data source**:

### `clock_speed`

### `flops_sp`

### `flops_dp`

### `eth_read_bw`

### `eth_write_bw`

### `lustre_read_bw`

### `lustre_write_bw`

### `lustre_read_requests`

### `lustre_write_requests`

### `lustre_open/close_events`

### `lustre_fsync`

### `lustre_create`