# Quick start with example design

##Simulator hierarchy
## DRAM

## Processor

## Memory
Overview:
Memory is formed by Controller. This is the top level to instantiate a DRAM system.

## Controller
Controller combines all parts of a DRAM system, including a DRAM tree, a Scheduler, a RowTable to count the statistics of a row and RowPolicy.

### DRAM tree:
The controller restores the root pointer pointing to the top level of the DRAM system.

### Scheduler:
Defined in src/Scheduler.h and specialized in src/Scheduler.cpp for some certain standards
RowTable: defined in src/Scheduler.h and specialized in src/Scheduler.cpp for some certain standards
Each row is identified by an int number.

### RowPolicy:

### RowTable:
maintains the metadata in the granularity of a row.
The metadata is maintained in the following structure:

```c++
struct Entry {
        int row;
        int hits;
        long timestamp;
}
```
   
Each row is specified by a list of id for each level in DRAM's hierarchy, represented in **vector\<int\>** in the implementation.

Member functions:

```c++
void update(typename T::Command cmd, const vector<int>& addr_vec, long clk)
```

* Update the metadata by Command cmd, _addr\_vec_ is the index of the target row, _clk_ specifies the time to serve the command, which is used for update _timestamp_.
The type of cmd is given by _spec_ in _ctrl_.

```c++
int get_hits(vector<int>& addr_vec)
```

* Return the hit number of a row. _addr_vec_ is the index to specify a row in a DRAM tree.

## Standard Specification


# Customize the simulator
