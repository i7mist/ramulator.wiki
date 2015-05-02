# Quick start with example design

##Simulator hierarchy
## DRAM

## Processor

## Memory
Overview:
Memory is formed by Controller. This is the top level to instantiate a DRAM system.

## Controller
Controller combines all parts of a DRAM system, including a DRAM tree, a Scheduler, a RowTable to count the statistics of a row and RowPolicy.
The controller's pointer (named _ctrl_) is stored in all members mentioned above. All functions registered in those members access the structure that records the state of the system referenced from _ctrl_.
   
Each row is specified by a list of id for each level in DRAM's hierarchy, represented in **vector\<int\>** in the implementation.

### DRAM tree:
The controller restores the root pointer pointing to the top level of the DRAM system.

### Scheduler:
Defined in src/Scheduler.h and specialized in src/Scheduler.cpp for some certain standards
RowTable: defined in src/Scheduler.h and specialized in src/Scheduler.cpp for some certain standards
Each row is identified by an int number.

### RowPolicy:
Includes some functions to get one row from the table that in a certain condition that can be processed in the following operations.

```c++
    enum class Type {
        Closed, Opened, Timeout, MAX
    } type = Type::Opened;
```
There are currently 3 types of rows in baseline design.
* Closed
* Opened
* Timeout

```c++
int timeout = 50;
```

Specify the timeout length.


### RowTable:
Maintains currently activated rows and their metadata.
The metadata is maintained by the following structure in _table_:

```c++
struct Entry {
        int row;
        int hits;
        long timestamp;
}
```

Member functions:

```c++
void update(typename T::Command cmd, const vector<int>& addr_vec, long clk)
```

* Update _table_ by Command cmd, _addr\_vec_ is the index of the target row, _clk_ specifies the time to serve the command, which is used for updating _timestamp_.
The type of cmd is given by _spec_ in _ctrl_.

```c++
int get_hits(vector<int>& addr_vec)
```

* Return the hit number of a row. _addr_vec_ is the index to specify a row in a DRAM tree.

## Standard Specification


# Customize the simulator