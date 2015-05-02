# Quick start with example design

##Simulator hierarchy
## DRAM

## Processor

## Memory
Overview:
Memory is formed by Controller. This is the top level to instantiate a DRAM system.

## Controller
Controller combines all parts of a DRAM system, including a DRAM tree, a Scheduler, a RowTable to count the statistics of a row and RowPolicy.

DRAM tree:

Scheduler: defined in src/Scheduler.h and specialized in src/Scheduler.cpp for some certain standards
RowTable: defined in src/Scheduler.h and specialized in src/Scheduler.cpp for some certain standards
Each row is identified by an int number.

RowPolicy:

RowTable: maintains the metadata in the granularity of a row.
The metadata is maintained in the following structure:
`    struct Entry {
        int row;
        int hits;
        long timestamp;
`
Each row is specified by a list of id for each level in DRAM's hierarchy, represented in **vector<int>** in the implementation.

Member functions:

`    void update(typename T::Command cmd, const vector<int>& addr_vec, long clk)
`

`    int get_hits(vector<int>& addr_vec)
`

## Standard Specification


# Customize the simulator
