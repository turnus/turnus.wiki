# Bottlenecks

The critical path of a weighted Directed Acyclic Graph is the longest weighted path from the source node to the sink node. Consequently, the critical path of a weighted Execution Task Graph (Turnus trace) can be used to pinpoint the actions that have the greatest impact on the program's overall execution time and throughput.

## Critical Path

**Class** : AlgorithmicPartialCriticalPathAnalysisCli

```
Command line parameters:
 -trace                [required] The trace file. Supported file extensions are: .trace and .tracez 
 -weight               [required] The action weights file. Supported file extensions is .exdf 
 -cminMemoryUsage      [optional] Minimize the memory usage required by the analysies (the cost will be that some analysies could be slower) 
 -out                  [optional] The root output directory for the generated files 
 -traceWeighter        [optional] The trace weighter used to weight the trace 
 ```


## Impact Analysis

Ranking actions based solely on their critical path (CP) participation is insufficient to accurately estimate potential reductions in CP length or improvements in throughput, especially when multiple parallel CPs exist in the Execution Trace Graph. To address this, a metric is introduced to precisely identify design bottlenecks by evaluating the reduction in CP length when the execution time of critical actions is decreased. By iteratively analyzing the impact of reducing clock cycles for each critical action, this approach identifies the actions that should be prioritized for optimization to enhance application throughput. This method bridges performance estimation with profiling and analysis, guiding effective design refactoring.


**Class** : AlgorithmicImpactAnalysisCli

```
Command line parameters:
 -trace                [required] The trace file. Supported file extensions are: .trace and .tracez 
 -weight               [required] The action weights file. Supported file extensions is .exdf 
 -cminMemoryUsage      [optional] Minimize the memory usage required by the analysies (the cost will be that some analysies could be slower) 
 -impactActions        [optional] Select the maximum number of most-critical actions that should be analysed during the impact analysis 
 -impactClassLevel     [optional] Perform the impact analysis at a actor-class level. Actions of the same actor-class are considered as the same when evaluating the ciritical path partecipation factor 
 -impactGridding       [optional] Select the gridding value for the impact analysis. As an example, a value 10 means that the analysis is perfomed for 10 different weigh reduction (i.e. 10%, 20%, ..., 100%) 
 -out                  [optional] The root output directory for the generated files 
 -traceWeighter        [optional] The trace weighter used to weight the trace 
```
