# Operating Systems — Final Project · Group 8

## CPU and Memory Resource Analysis in Real Computing Systems

**Topic 2 | Alibaba Cluster Trace 2017**

[Project website](https://doris0617-glitch.github.io/cindy.github.io/index.html) · [Source code](https://github.com/doris0617-glitch/cindy.github.io) · [Official dataset](https://github.com/alibaba/clusterdata/tree/master/cluster-trace-v2017)

## 1. Project Overview

This project investigates CPU and memory utilization in a real computing cluster using Alibaba Cluster Trace 2017. We analyze resource usage across machines and over time, examine the relationship between CPU and memory demand, and identify resource imbalance. The findings are interpreted in the context of operating-system resource management and cluster scheduling, with attention to the limitations of utilization measurements.

The online technical report covers the introduction, research questions, dataset, methodology, results, discussion, lessons learned, conclusion, reproducibility, and references.

## 2. Research Questions

- **RQ1 — CPU variability:** How does CPU use vary across machines and observation times?
- **RQ2 — Resource coupling:** How are CPU and memory usage related, and when do they diverge?
- **RQ3 — Resource imbalance:** Which machines or periods show unequal utilization, and what are the OS interpretation limits?

## 3. Dataset

| Item | Description |
| --- | --- |
| Source | Alibaba Cluster Trace 2017 |
| Original file | `server_usage.csv` |
| Records in the reported subset | 187,963 |
| Machines | 1,310 |
| Observation period | 11.92 hours |
| Missing CPU values | 1 |
| Valid CPU–memory pairs | 187,962 |
| Utilization unit | Percent (%) |
| Timestamp unit | Seconds |

The original trace includes timestamps, machine identifiers, CPU, memory and disk utilization, and 1-, 5-, and 15-minute load averages. The team retained the record with missing CPU utilization in the cleaned dataset and excluded it from analyses requiring valid paired CPU and memory values.

Refer to the [dataset section](https://doris0617-glitch.github.io/cindy.github.io/dataset.html) for the schema, preprocessing details, quality checks, and sample records.

## 4. Methodology

| Task | Analysis | Main outputs |
| --- | --- | --- |
| Task 1 — Dataset exploration | Schema inspection, preprocessing and data-quality assessment | Dataset profile, field definitions and sample records |
| Task 2 — CPU utilization | Distribution, time-series and machine-level comparisons | CPU histogram, time series, per-machine mean histogram and boxplot |
| Task 3 — Memory utilization | Memory distribution, CPU–memory correlation and mismatch analysis | Memory histogram, scatter plot and correlation statistics |
| Task 4 — Resource imbalance | Utilization categories, heatmap and temporal category transitions | Heatmap, category proportions and transition matrix |

The report's Task 4 utilization thresholds are:

| Category | Utilization |
| --- | --- |
| Low | Below 20% |
| Medium | 20% to below 40% |
| High | 40% or above |

Task 3 uses separate mismatch thresholds (below 30% and at least 70%). These definitions must not be conflated with Task 4.

## 5. Experimental Results

- CPU utilization is examined at both observation and machine levels. Figure 3 summarizes the mean CPU utilization of all 1,310 machines.
- Of 187,962 valid CPU–memory pairs, 614 (0.327%) exhibit low CPU and high memory utilization; no pairs exhibit high CPU and low memory under the Task 3 mismatch thresholds.
- Of 185,982 valid consecutive same-machine observation pairs separated by exactly 300 seconds, 34,165 (18.37%) changed utilization category and 151,817 remained stable.
- Figure 7 uses hourly machine averages, while the transition table uses individual consecutive observations. These are different units of analysis.

See the [results and figures](https://doris0617-glitch.github.io/cindy.github.io/results.html) and [discussion](https://doris0617-glitch.github.io/cindy.github.io/discussion.html) for the complete charts, interpretations and limitations.

### OS Interpretation and Limitations

Resource-utilization differences can motivate investigation of workload allocation, scheduling and resource management. However, utilization alone does not measure application latency, establish causation, or prove that the OS or cluster scheduler is inefficient. The results describe the selected trace period and should not be generalized to all workloads without further evidence.

## 6. Repository Structure

```text
cindy.github.io/
├── index.html
├── dataset.html
├── methodology.html
├── results.html
├── discussion.html
├── conclusion.html
├── references.html
├── analysis/
│   └── analyze.py
├── assets/
├── requirements.txt
└── README.md
```

The HTML pages and assets contain the integrated technical report. The Python script provides a separate trace-based analysis workflow.

## 7. Installation

Clone the repository and install the dependencies using Python 3:

```bash
git clone https://github.com/doris0617-glitch/cindy.github.io.git
cd cindy.github.io
python -m pip install -r requirements.txt
```

The analysis uses Pandas, NumPy and Matplotlib.

## 8. Reproducibility

### Run the available analysis script

1. Obtain the official, headerless `server_usage.csv` from the [Alibaba Cluster Trace 2017 repository](https://github.com/alibaba/clusterdata/tree/master/cluster-trace-v2017).
2. Create a local `data/` directory and place the CSV in it.
3. From the repository root, run:

```bash
python analysis/analyze.py --input data/server_usage.csv --output analysis_output --every 5 --seed 42
```

For a large source file, increase `--every` to keep the sample within the script's selected-record limit. To inspect all available options, run:

```bash
python analysis/analyze.py --help
```

The script exports utilization charts, a machine summary, category-transition counts, and analysis metadata to the chosen output directory.

### Scope of reproducibility

The available script uses seeded Bernoulli sampling and its own category conventions. Its default category cutoffs are 30% and 70%, with right-inclusive interval boundaries; its transition counts use consecutive sampled observations without enforcing an exact 300-second separation. It is **not** the exact pipeline that produced the team's published figures and Table 4.

The normalized `data/cleaned_server_usage.csv` and individual member scripts/notebooks cited in the online report are not currently present in this repository. To reproduce the published numerical results exactly, the original team preprocessing and analysis files, input subset (or instructions to reconstruct it), and execution settings are required. The published figures and reported statistics are retained as documented results; the available script must not be presented as an exact reproduction of them.

## 9. Group Members and Individual Contributions

| Role | Member | Contribution |
|---|---|---|
| A | 沈育廷 (1120416) | Data Preprocessing; Source retrieval, data cleaning, standardized CSV preparation, validation and reproducible preprocessing scripts. |
| B | 黃筠喬 (1131223) | Dataset Exploration (Task 1); Schema and field definitions, dataset profiling, missing-value and data-quality reports, and representative records. |
| C | 趙婕宇 (1120302) | CPU Analysis (Task 2); CPU utilization distribution, time-series patterns, machine-level comparisons and technical interpretation. |
| D | 張芸淇 (1120304) | Memory Analysis (Task 3); Memory utilization distribution, CPU–memory correlation, scatter plots and analytical interpretation. |
| E | 施昀圻 (1140456) | Resource Imbalance (Task 4); CPU utilization categories, resource-imbalance heatmaps and scheduling or allocation implications. |
| F | 唐翊熏 (1131629) | Website & Report Integration; Responsive website development, figure and report integration, GitHub Pages preparation, presentation consolidation and supplementary 300-second category-transition analysis. |

## 10. References

- [Alibaba ClusterData — official repository](https://github.com/alibaba/clusterdata)
- [Alibaba Cluster Trace 2017 — documentation](https://github.com/alibaba/clusterdata/blob/master/cluster-trace-v2017/trace_201708.md)
- [Alibaba Cluster Trace 2017 — schema](https://github.com/alibaba/clusterdata/blob/master/cluster-trace-v2017/schema.csv)
- [Group 8 — online technical report](https://doris0617-glitch.github.io/cindy.github.io/index.html)
