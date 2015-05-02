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

## Standard Specification


# Customize the simulator
