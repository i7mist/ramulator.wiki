# Quick start with example simulator

There exists two example simulator instantiation for DRAM trace and CPU trace. (src/Main.cpp)
For the guidance to these two examples, please refer to [CMU-SAFARI/ramulator](https://github.com/CMU-SAFARI/ramulator)

# Initialize a simulation in C++

# Simulator hierarchy
(All function/variable names are _italicized_.)

## Overview


## Memory
Overview:
Memory is formed by a vector of controllers. and each controller simulates the control of a channel. This is the top level to instantiate a DRAM system.

## Controller
Controller combines all parts of a DRAM channel, including a DRAM tree (from _channel_ level), a _scheduler_, a _rowtable_ to store the metadata of activated rows, _rowpolicy_ to select rows that is to be applied to speculative commands and _refresh_ to schedule refresh commands separately from scheduler for other commands. It also saves requests sent to this controller, and separate them in three categories: read requests, write requests and other requests (e.g. refresh)

The controller's pointer (named _ctrl_) is stored in all members mentioned above. All functions registered in those members access the structure that records the state of the system referenced from _ctrl_.

Each row is specified by a list of id for each level in DRAM's hierarchy, represented in **vector\<int\>** in the implementation, and the vector is generally named as _addr\_vec_.

The function _tick_ is used to progress the simulator for a cycle.

### DRAM tree:
The controller stores the root pointer pointing to the top level of the DRAM system.

### Scheduler:
The class Scheduler is used to simulate the memory scheduler. 3 scheduling mechanisms are implemented in the baseline design.

```c++
enum class Type {
    FCFS, FRFCFS, FRFCFS_Cap, MAX
} type = Type::FRFCFS;
```
The mechanism is specified by _type_. Default mechanism is FRFCFS (First Ready, First Come First Serve)

```c++
list<Request>::iterator get_head(list<Request>& q)
```

This interface is used to extract the request with the highest priority in current scheduling mechanism.

```c++
typedef list<Request>::iterator ReqIter;
function<ReqIter(ReqIter, ReqIter)> compare[int(Type::MAX)]
```

To customize your own scheduler, you can simply add compare function for the new scheduling mechanism.

### RowPolicy:
Generally, This class can be used to get some activated rows in the DRAM that meet a certain condition.
When we couldn't find a command to schedule, we do something speculative. (e.g. to precharge a row) The use of RowPolicy is to decide which row should be applied the speculative command to. It includes some functions to get one row under a certain condition from the rowtable.

```c++
enum class Type {
    Closed, Opened, Timeout, MAX
} type = Type::Opened;
```
3 types of row policy are supported. Selected type is stored in member variable _type_. Default value is Type::Opened.

* Closed: Return the first row in the rowtable that is ready for the command.
* Opened: Return an empty indexing vector. (This is the default value, which causes no row to be precharged.)
* Timeout: Return the first row in the rowtable that is ready for the command and has been timeout.

```c++
int timeout = 50;
```

Specify the timeout length. (For Type::Timeout)

```c++
vector<int> get_victim(typename T::Command cmd)
```

Get the victim row for command _cmd_:

```c++
function<vector<int>(typename T::Command)> policy[int(Type::MAX)]
```

_policy_ is a lambda table to handle different row policy. If you want to add a row policy, please add a new type in enum class Type and add the corresponding handler in _policy_.

// split policy and mechanism?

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

### Refresh:
This is a refresh scheduler. Currently it supports all-bank refresh and per-bank refresh.


## Standard Specification


# Customize the simulator