# EAPS: Energy-Aware Job Scheduling for Power-Capped High-Performance Computing Systems

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1_8aFYXYH3f0xCaggTIrmtV_FbTyQibAt)

**Notebooks:** [Scheduling study (Colab)](https://colab.research.google.com/drive/1_8aFYXYH3f0xCaggTIrmtV_FbTyQibAt) · [GEOPM power calibration (Kaggle)](https://www.kaggle.com/code/kyrianadimora/geopm-validation)  
**Data:** [ALCF Public Data](https://reports.alcf.anl.gov/data/)  
**Paper:** IEEE Transactions on Computers (under review)

---

## Overview

Large computing facilities increasingly operate under a facility-wide **power cap**, yet their job schedulers treat every powered-on node as free capacity. Under a cap, an idle node still draws about half of its busy power. It also occupies part of the power budget, so it wastes energy and blocks jobs that could otherwise run.

**EAPS** (Energy-Aware Power-State Scheduler) coordinates three decisions in every 60-second scheduling round:

1. **Power-aware admission.** A job starts only if total facility power stays under the cap. When the cap blocks a start, the job runs at a reduced frequency instead.
2. **Demand-adaptive warm pool.** The scheduler keeps just enough idle nodes on to absorb expected demand and switches the rest off.
3. **Pluggable job ordering.** Shortest-job-first by default; a learned policy can be substituted.

Node power levels are calibrated on **10.7 million GEOPM measurements** from the Argonne Leadership Computing Facility. They are validated on **864 nodes held out from calibration** (7.3% mean absolute percentage error).

## Key results

Production job traces from ALCF Polaris (in production), Mira (retired at the end of 2019), and Cooley (retired at the end of 2023); 40 paired windows of 500 jobs per system; 95% bootstrap confidence intervals.

**EAPS vs. the strongest baseline under an 85% power cap.** The baseline is EASY backfilling with shortest-job-first ordering and timeout-based node power-down.

| System  | Energy  | Throughput           | Mean wait              |
|---------|---------|----------------------|------------------------|
| Polaris | −11.9%  | no significant change | no significant change |
| Mira    | −17.0%  | +10.6%               | no significant change  |
| Cooley  | −14.9%  | +7.5%                | no significant change  |

- No power-cap violations in any run.
- 22%–59% less energy than EASY backfilling with all nodes always on.
- Savings hold across every power-state assumption tested: off-state power, boot time, compute-bound share, and baseline timeout.

<p align="center">
  <img src="figures/fig_energy.png" width="95%" alt="Energy change of EAPS"/>
</p>
<p align="center"><sub>Energy change with 95% confidence intervals: (a) vs. the strongest baseline, (b) vs. EASY with all nodes always on.</sub></p>

<p align="center">
  <img src="figures/fig_service.png" width="46%" alt="Service under the cap"/>
  <img src="figures/fig_sensitivity.png" width="46%" alt="Sensitivity"/>
</p>
<p align="center"><sub>Left: service under the cap. Right: energy saving under varied power-state assumptions (Polaris, 85% cap).</sub></p>

## Reproducing the results

### Scheduling study (Google Colab)

Open the [Colab notebook](https://colab.research.google.com/drive/1_8aFYXYH3f0xCaggTIrmtV_FbTyQibAt), choose **Runtime → Run all**, and upload the three ALCF job traces when prompted:

- `ANL-ALCF-DJC-POLARIS_20240101_20241031.csv.gz`
- `ANL-ALCF-DJC-MIRA_20190101_20191231.csv.gz`
- `ANL-ALCF-DJC-COOLEY_20190101_20191231.csv.gz`

The notebook runs every policy with and without the power cap, runs the sensitivity study, and downloads the results.

### GEOPM power calibration (Kaggle)

The node power levels used by the simulator are calibrated and validated in the [GEOPM validation notebook on Kaggle](https://www.kaggle.com/code/kyrianadimora/geopm-validation). It uses a node-disjoint hold-out, giving a mean absolute error of 8.93 W (mean absolute percentage error 7.33%) on 864 unseen nodes.

### Local

```bash
git clone https://github.com/myandelaepu/EAPS.git
cd EAPS
```

```bash
pip install -r requirements.txt

# Main study for one system (85% cap, 40 paired windows)
python code/ea_powersim.py --trace data/ANL-ALCF-DJC-COOLEY_20190101_20191231.csv.gz \
       --machine COOLEY --cap 0.85 --max-windows 40 --out results/COOLEY_cap85

# Sensitivity study
python code/ea_powersim.py --trace data/ANL-ALCF-DJC-POLARIS_20240101_20241031.csv.gz \
       --machine POLARIS --cap 0.85 --sweep --policies easy_pd_sjbf,ea \
       --max-windows 40 --out results/POLARIS_sweep

# Figures and statistics
python code/make_figures.py --results results --out figures --png

# GEOPM node power calibration (node-disjoint hold-out); also available as a Kaggle notebook
python code/geopm_calibrate.py --data-dir data/geopm --cap 155 \
       --agent power_balancer --benchmark dgemm --out results_geopm

# Self-test without data
python code/ea_powersim.py --synthetic --debug --out selftest
```

### Optional: learned job ordering

`code/gat_order.py` trains a graph-attention ordering policy and evaluates it in the same simulator, in place of shortest-job-first. The policy is trained, selected on validation windows, and tested on the main-study windows, which are kept separate from training. Run `notebooks/EAPS_GAT_ordering_run.ipynb` in Colab.

## Energy model

| Node state                  | Power                              | Source                     |
|-----------------------------|------------------------------------|----------------------------|
| Busy at frequency ratio *r* | P_idle + (P_busy − P_idle) · r³    | P_busy = 149.48 W (GEOPM)  |
| Idle                        | 69.86 W                            | GEOPM                      |
| Off                         | 10 W (5–20 W in sensitivity study) | Assumption                 |
| Booting                     | P_busy for 300 s (120–600 s)       | Assumption                 |

A job's runtime at frequency ratio *r* scales as t · (β/r + 1 − β), with β = 0.7 (0.5–0.9 in the sensitivity study). Energy is the power of every node integrated over time, and the cap is checked in every round. No value is scaled or adjusted.

## Repository layout

```text
code/
  ea_powersim.py        trace-driven simulator: EAPS and all baselines
  gat_order.py          optional learned graph-attention ordering
  make_figures.py       figures and statistics from results/
  geopm_calibrate.py    node-disjoint GEOPM power calibration
notebooks/
  EAPS_energy_run.ipynb           main study (Colab)
  EAPS_GAT_ordering_run.ipynb     learned ordering (Colab)
results/                per-window outputs of the main study
figures/                generated figures and stats.json
paper/                  LaTeX source of the manuscript
requirements.txt
```

## Related work from this research program

| Component | Focus | Venue |
|-----------|-------|-------|
| GNN-RL    | Utilization and throughput with graph reinforcement learning | Future Generation Computer Systems |
| HARMONIC  | Uncertainty-aware multi-objective resource management | IEEE Transactions on Parallel and Distributed Systems, 2025 |
| EAPS      | Energy under facility power caps | IEEE Transactions on Computers (under review) |

## Citation

```bibtex
@article{Adimora2026EAPS,
  author  = {Kyrian C. Adimora and Hongyang Sun},
  title   = {{EAPS}: Energy-Aware Job Scheduling for Power-Capped
             High-Performance Computing Systems},
  journal = {IEEE Transactions on Computers},
  note    = {Under review},
  year    = {2026}
}
```

## Acknowledgment

This research is supported in part by the US National Science Foundation under Grant #2441633. It used data generated from resources of the Argonne Leadership Computing Facility, a U.S. Department of Energy Office of Science User Facility supported under Contract DE-AC02-06CH11357.
