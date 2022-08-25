# Experiment 1: nominal utilization

## Reproducibility
**_Our Input Configuration_**
| Utilizations levels | Criticality Factor | HI-crit proportion | Tasksets Size | Max Harmonicity |
|:--------------------:|:---------------:|:---------------:|:----------------------:|:----------------------:|
|        [1.6, 2.1]       |      2      |      0.5      |          12         |          2        |

![](https://gitlab.com/thesisBottaroMattia/mcs-vs-tsp-a-comparison/uploads/02a985aafd69669699db09d738ec9582/we_vs_authors_1.png)

## Realism
**_Input Configuration_**
| Utilizations levels | Criticality Factor | HI-crit proportion | Tasksets Size | Max Harmonicity |
|:--------------------:|:---------------:|:---------------:|:----------------------:|:----------------------:|
|        [1.6, 1.875]       |      2      |      0.5      |          12         |          2        |

### Overall
| Actually schedulable | Deadline missed | Budget exceeded | Safe boundary exceeded |
|:--------------------:|:---------------:|:---------------:|:----------------------:|
|        88.98%        |      0.16%      |      9.27%      |          1.60%         |

![](https://gitlab.com/thesisBottaroMattia/mcs-vs-tsp-a-comparison/-/raw/develop/results/xu-burns-real-execution/results_to_be_published/results_with_cumulative_histogram/exp_1/overall_1.png)

### Guilty tasks profiling
![](https://gitlab.com/thesisBottaroMattia/mcs-vs-tsp-a-comparison/-/raw/develop/results/xu-burns-real-execution/results_to_be_published/results_with_cumulative_histogram/exp_1/BE_by_budget.png)

![](https://gitlab.com/thesisBottaroMattia/mcs-vs-tsp-a-comparison/-/raw/develop/results/xu-burns-real-execution/results_to_be_published/results_with_cumulative_histogram/exp_1/BE_by_period.png)

![](https://gitlab.com/thesisBottaroMattia/mcs-vs-tsp-a-comparison/-/raw/develop/results/xu-burns-real-execution/results_to_be_published/results_with_cumulative_histogram/exp_1/BE_by_util.png)

## Utilization quantification
**_Input Configuration_**
| Utilizations levels | HI-crit proportion | Tasksets Size | Max Harmonicity |
|:--------------------:|:---------------:|:----------------------:|:----------------------:|
|        [1.0, 1.875]       |      0.5      |          12         |          2        |

### Schedulability analysis comparison
![](https://gitlab.com/thesisBottaroMattia/mcs-vs-tsp-a-comparison/uploads/9d17ada0e6c6568385d4059742d8125c/result_1.png)

### Empirical utilization comparison
![](https://gitlab.com/thesisBottaroMattia/mcs-vs-tsp-a-comparison/uploads/7c093071c50f95bed8321ce85347f114/comparison_core_1.png)

# Experiment 2: criticality factor

## Reproducibility
**_Our Input Configuration_**
| Utilizations levels | Criticality Factor | HI-crit proportion | Tasksets Size | Max Harmonicity |
|:--------------------:|:---------------:|:---------------:|:----------------------:|:----------------------:|
|        [1.6, 2.1]       |      [1.5, 4]      |      0.5      |          12         |          2        |

![](https://gitlab.com/thesisBottaroMattia/mcs-vs-tsp-a-comparison/uploads/5a9e7739780b852f651d0625614b8ff4/we_vs_authors_2.png)

## Realism
**_Input Configuration_**
| Utilizations levels | Criticality Factor | HI-crit proportion | Tasksets Size | Max Harmonicity |
|:--------------------:|:---------------:|:---------------:|:----------------------:|:----------------------:|
|        [1.6, 1.875]       |      [1.5, 4]      |      0.5      |          12         |          2        |

### Overall
| Actually schedulable | Deadline missed | Budget exceeded | Safe boundary exceeded |
|:--------------------:|:---------------:|:---------------:|:----------------------:|
|        87.67%        |      0.16%      |      10.60%      |          1.56%         |

![](https://gitlab.com/thesisBottaroMattia/mcs-vs-tsp-a-comparison/-/raw/develop/results/xu-burns-real-execution/results_to_be_published/results_with_cumulative_histogram/exp_2/overall_2.png)

### Guilty tasks profiling
![](https://gitlab.com/thesisBottaroMattia/mcs-vs-tsp-a-comparison/-/raw/develop/results/xu-burns-real-execution/results_to_be_published/results_with_cumulative_histogram/exp_2/BE_by_budget.png)

![](https://gitlab.com/thesisBottaroMattia/mcs-vs-tsp-a-comparison/-/raw/develop/results/xu-burns-real-execution/results_to_be_published/results_with_cumulative_histogram/exp_2/BE_by_period.png)

![](https://gitlab.com/thesisBottaroMattia/mcs-vs-tsp-a-comparison/-/raw/develop/results/xu-burns-real-execution/results_to_be_published/results_with_cumulative_histogram/exp_2/BE_by_util.png)

# Experiment 3: HI-crit tasks proportion

## Reproducibility
**_Our Input Configuration_**
| Utilizations levels | Criticality Factor | HI-crit proportion | Tasksets Size | Max Harmonicity |
|:--------------------:|:---------------:|:---------------:|:----------------------:|:----------------------:|
|        [1.6, 2.1]       |      2      |      [0.1, 0.9]      |          12         |          2        |

![](https://gitlab.com/thesisBottaroMattia/mcs-vs-tsp-a-comparison/uploads/1940f33fb26c99e7a69c3fd3b93f94f3/we_vs_authors_3.png)

## Realism
**_Input Configuration_**
| Utilizations levels | Criticality Factor | HI-crit proportion | Tasksets Size | Max Harmonicity |
|:--------------------:|:---------------:|:---------------:|:----------------------:|:----------------------:|
|        [1.6, 1.875]       |      2      |      [0.5, 0.9]      |          12         |          2        |

### Overall
| Actually schedulable | Deadline missed | Budget exceeded | Safe boundary exceeded |
|:--------------------:|:---------------:|:---------------:|:----------------------:|
|        90.93%        |      0.33%      |      8.31%      |          0.44%         |

![](https://gitlab.com/thesisBottaroMattia/mcs-vs-tsp-a-comparison/-/raw/develop/results/xu-burns-real-execution/results_to_be_published/results_with_cumulative_histogram/exp_3/overall_3.png)

### Guilty tasks profiling
![](https://gitlab.com/thesisBottaroMattia/mcs-vs-tsp-a-comparison/-/raw/develop/results/xu-burns-real-execution/results_to_be_published/results_with_cumulative_histogram/exp_3/BE_by_budget.png)

![](https://gitlab.com/thesisBottaroMattia/mcs-vs-tsp-a-comparison/-/raw/develop/results/xu-burns-real-execution/results_to_be_published/results_with_cumulative_histogram/exp_3/BE_by_period.png)

![](https://gitlab.com/thesisBottaroMattia/mcs-vs-tsp-a-comparison/-/raw/develop/results/xu-burns-real-execution/results_to_be_published/results_with_cumulative_histogram/exp_3/BE_by_util.png)

## Utilization quantification
**_Input Configuration_**
| Utilizations levels | HI-crit proportion | Tasksets Size | Max Harmonicity |
|:--------------------:|:---------------:|:----------------------:|:----------------------:|
|        [1.0, 1.875]       |      [0.2, 0.8]      |          12         |          2        |

### Schedulability analysis comparison
![](https://gitlab.com/thesisBottaroMattia/mcs-vs-tsp-a-comparison/uploads/71963afdf8297ecf0155c13c06e7c2de/result_3.png)

### Empirical utilization comparison
![](https://gitlab.com/thesisBottaroMattia/mcs-vs-tsp-a-comparison/uploads/56697343f74e76a88b21b80fb38726a5/comparison_core.png)

# Experiment 4: taskset size

## Reproducibility
**_Our Input Configuration_**
| Utilizations levels | Criticality Factor | HI-crit proportion | Tasksets Size | Max Harmonicity |
|:--------------------:|:---------------:|:---------------:|:----------------------:|:----------------------:|
|        [1.6, 2.1]       |      2      |      0.5      |          {8, 10, 12, 15, 20, 25, 30, 35}         |          35        |

![](https://gitlab.com/thesisBottaroMattia/mcs-vs-tsp-a-comparison/uploads/963af78a8f6a4d856495b09e398751f2/we_vs_authors_4.png)

## Realism
**_Input Configuration_**
| Utilizations levels | Criticality Factor | HI-crit proportion | Tasksets Size | Max Harmonicity |
|:--------------------:|:---------------:|:---------------:|:----------------------:|:----------------------:|
|        [1.6, 1.875]       |      2      |      0.5      |     {15, 20, 21, 22, 23, 24, 25, 30, 35}         |          35        |

### Overall
| Actually schedulable | Deadline missed | Budget exceeded | Safe boundary exceeded |
|:--------------------:|:---------------:|:---------------:|:----------------------:|
|        43.87%        |      0.42%      |      54.37%      |          1.35%         |

![](https://gitlab.com/thesisBottaroMattia/mcs-vs-tsp-a-comparison/-/raw/develop/results/xu-burns-real-execution/results_to_be_published/results_with_cumulative_histogram/exp_4/overall_4.png)

### Guilty tasks profiling
![](https://gitlab.com/thesisBottaroMattia/mcs-vs-tsp-a-comparison/-/raw/develop/results/xu-burns-real-execution/results_to_be_published/results_with_cumulative_histogram/exp_4/BE_by_budget.png)

![](https://gitlab.com/thesisBottaroMattia/mcs-vs-tsp-a-comparison/-/raw/develop/results/xu-burns-real-execution/results_to_be_published/results_with_cumulative_histogram/exp_4/BE_by_period.png)

![](https://gitlab.com/thesisBottaroMattia/mcs-vs-tsp-a-comparison/-/raw/develop/results/xu-burns-real-execution/results_to_be_published/results_with_cumulative_histogram/exp_4/BE_by_util.png)

## Utilization quantification
**_Input Configuration_**
| Utilizations levels | HI-crit proportion | Tasksets Size | Max Harmonicity |
|:--------------------:|:---------------:|:----------------------:|:----------------------:|
|        [1.0, 1.875]       |      [0.5]      |        {15, 20, 21, 22, 23}          |          2        |
### Schedulability analysis comparison
![](https://gitlab.com/thesisBottaroMattia/mcs-vs-tsp-a-comparison/uploads/bda42ed3a4b430ca7cd24605b15dac2a/result_4.png)

### Empirical utilization comparison
![](https://gitlab.com/thesisBottaroMattia/mcs-vs-tsp-a-comparison/uploads/3021fb8cd7336edc18a4400fe33bafc7/TSP_util_for_each_core.png)

# Why we choose only the _SEMI-2 WF_ approach

## Experiment 1
![](https://gitlab.com/thesisBottaroMattia/mcs-vs-tsp-a-comparison/uploads/c01be7bc13d28b22f2a89c247c859558/result_taskset_sched_1.png)

## Experiment 2
![](https://gitlab.com/thesisBottaroMattia/mcs-vs-tsp-a-comparison/uploads/035919d6c237e9dd0a83251251098abb/result_taskset_sched_2.png)

## Experiment 3
![](https://gitlab.com/thesisBottaroMattia/mcs-vs-tsp-a-comparison/uploads/cb050a7e7fa22c604b8ec4532c27b5bb/result_taskset_sched_3.png)

## Experiment 4
![](https://gitlab.com/thesisBottaroMattia/mcs-vs-tsp-a-comparison/uploads/5ead0d31505381a1af9382a8b97606c3/result_taskset_sched_4.png)
