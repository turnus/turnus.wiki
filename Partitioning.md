# Partitioning

An important property of a dataflow program is the composability of its components, known as actors. This composability allows a program to be executed on various types of platforms (e.g., platforms with different numbers of processing units) without affecting its implementation. The connection between a program and its target platform is established by assigning dataflow actors to the available processing units through a partitioning configuration. Determining such a configuration to satisfy a given objective function has been proven to be NP-complete, even in the case of just two processors. In commonly used terminology, partitioning refers to the mapping of an application in the spatial domain and is also referred to as binding.

Turnus offers different tools for partitioning dataflow programs.

## Workload Balance

Workload balance calculates the total workload for each actor based on the sum of processing times for its tasks. Actors are sorted by their workloads in descending order, and partitioning is performed by assigning each actor to the processor with the smallest current workload. This strategy aims to evenly distribute workloads across processors, reducing the load on the most occupied processor and improving overall system performance.

**Class** : WorkloadBalancePartitioningCli

````
Command line parameters:
 -trace                [required] The trace file. Supported file extensions are: .trace and .tracez 
 -weight               [required] The action weights file. Supported file extensions is .exdf 
 -out                  [optional] The root output directory for the generated files 
 -scheduling           [optional] Specifies the scheduling policy that will be used by the post-processor simulation 
 -traceWeighter        [optional] The trace weighter used to weight the trace 
 -units                [optional] Defines the number of units available for partitioning the actors 
````


## Dynamic Round Robin

Use the Turnus Simulation engine to create a partitioning using the dynamic round robin scheduling. 

**Class** : DynamicRRPartitioningCli 

```
Command line parameters:
 -trace                [required] The trace file. Supported file extensions are: .trace and .tracez 
 -units                [required] Defines the number of units available for partitioning the actors 
 -weight               [required] The action weights file. Supported file extensions is .exdf 
 -bufferFile           [optional] The file with buffer sizes used for the analysis 
 -communicationWeight  [optional] The communication weights file. Supported file extensions is .cxdf 
 -defaultBuffer        [optional] The default buffer size used for the analysis when a specific size is not provided 
 -name                 [optional] Specify the name of the analysis. 
 -out                  [optional] The root output directory for the generated files 
 -releaseAfterProcessing [optional] Release the space in fifos after processing, not after reading. 
 -schedulingWeight     [optional] The scheduling weights file. Supported file extensions is .sxdf 
 -traceWeighter        [optional] The trace weighter used to weight the trace 
 -writeHit             [optional] Defines a constant to be assigned as latency for write hit. 
 -writeMiss            [optional] Defines a constant to be assigned as latency for write miss. 
```


## Tabu Search

## External Graph and Hypergraph Partitioning Tools