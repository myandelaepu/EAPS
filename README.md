# EAPS: An Energy-Aware Power-State Scheduler for Power-Capped High-Performance Computing Systems

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1_8aFYXYH3f0xCaggTIrmtV_FbTyQibAt)

**Notebooks:** [Full v2 study (Colab)](https://colab.research.google.com/drive/1wAaVE5B3sWmyAv1qA80JPaR-olffkQLa) · [v2b robustness of the final configuration (Colab)](https://colab.research.google.com/drive/1qgC5uHvUgm2P7_c92EvDKjh377P0vbLf) · [Aurora study (Colab)](https://colab.research.google.com/drive/1x3Wv5N9LbzDN3ZbPh0NSke6nO9oWLVxF) · [v3 capability jobs and GPU-node power (Colab)](https://colab.research.google.com/drive/1gRrStxs3l9Os3gO3-uI1mSsHkKfthA40) · [v4 final reviewer checks (Colab)](https://colab.research.google.com/drive/1O0jauZl4yUGzVTeUICvy9vD5R_2cYp3j) · [v5 cap levels, boot-rate limits and GPU curves (Colab)](https://colab.research.google.com/drive/1TmHuLWYqY91vnS12iA04uUbncx_Yl6B-) · [Scheduling study, v1 (Colab)](https://colab.research.google.com/drive/1_8aFYXYH3f0xCaggTIrmtV_FbTyQibAt) · [Mechanism ablation and sensitivity (Colab)](https://colab.research.google.com/drive/1ZAy2AIxDlnaIOmJhB40MxMV3mFUdo-Vy) · [GEOPM power calibration (Kaggle)](https://www.kaggle.com/code/kyrianadimora/geopm-validation)  
**Data:** [ALCF Public Data](https://reports.alcf.anl.gov/data/) · curated job traces on [IEEE DataPort](https://doi.org/10.21227/bhfr-wx19) (DOI: 10.21227/bhfr-wx19)  
**Paper:** under review

---

## Overview

Large computing facilities increasingly operate under a facility-wide **power cap**, yet their job schedulers decide which jobs to start from node availability alone. Once running jobs and idle nodes fill the power budget, a waiting job cannot start even when nodes are free, so the machine wastes both energy and capacity.

**EAPS** (Energy-Aware Power-State Scheduler) coordinates three decisions in every 60-second scheduling round:

1. **Cap-aware admission with frequency selection.** A job starts only if total facility power stays under the cap. When the cap, rather than node availability, blocks a start, the job runs at the highest reduced frequency that fits. The EASY backfilling test uses the job's stretched time limit, so slowed jobs cannot delay the reserved job's nodes.
2. **Release before slowing, with break-even power-down.** Idle nodes beyond what waiting jobs can use under the cap are switched off after the energy break-even time of a power cycle (6.7 minutes), adjusted by a short-term demand forecast; when the cap blocks a job, surplus idle power is released before any job is slowed.
3. **Pluggable job ordering.** Shortest-job-first by default; a learned policy can be substituted.

Busy and idle node power are taken from **10.7 million GEOPM measurements** from the Argonne Leadership Computing Facility. A node-disjoint check on **864 held-out nodes** measures how far individual nodes deviate from those levels (7.3% mean absolute percentage error).

## Key results

Production job traces from ALCF Aurora (exascale, in production since 2025), Polaris (in production), Mira (retired at the end of 2019), and Cooley (retired at the end of 2023); 40 paired windows of 500 jobs per system; 95% bootstrap confidence intervals.

**The baseline matters.** If timeout power-down is modeled as acting only while the queue is empty, a single job blocked by the cap keeps every idle node on. Correcting this alone lowers the baseline's energy by 7.4%–15.2%, and a frequency-shaped admission scheduler appears to save 7.5%–17.9% against the queue-gated baseline but 0.1%–4.4% against the corrected one. All results below use baselines that power nodes down as production resource managers do.

**EAPS vs. the strongest baseline under an 85% power cap** (EASY backfilling, shortest-job-first order, 30-minute timeout power-down):

| System  | Energy  | Throughput            | Mean wait              |
|---------|---------|-----------------------|------------------------|
| Aurora  | −13.8%  | no significant change | −46.4%                 |
| Polaris | −7.3%   | no significant change | no significant change  |
| Mira    | −3.5%   | +1.8%                 | no significant change  |
| Cooley  | −6.3%   | +5.3%                 | no significant change  |

- Nominal facility power never exceeds the cap. With node power variation drawn from the GEOPM data (averaged over each job's nodes), a 2% admission margin removes every overshoot while EAPS still saves 5.9%–13.0%. With correlated variation (one 7.5% multiplier per job), a 5% margin limits overshoots to 0.2%–0.9% of rounds (at most 5.3%; the baseline reaches 7.0%) while EAPS saves 5.7%–14.5%, so hardware power limits should stay in force.
- In steady state (2,000-job windows, measured per unit of work between warm-up and the last arrival), EAPS uses 5.4%–11.8% less energy than the strongest baseline and 1.0%–2.0% less than FA on Polaris, Cooley and Aurora.
- Where slowing a job costs energy (power exponent 1.5, compute-bound share 0.9), FA's saving disappears on three systems while EAPS still saves 0.7%–10.6%; extending time limits by the worst case 1/r changes the saving by at most 0.2 points.
- Head jobs start later than their reservation less often under EAPS (11%–19%) than under the strongest baseline (16%–29%).
- Learned or perfect demand forecasts change energy by at most 0.5% on all four systems.
- At caps of 75%, 80%, 90% and 95% of peak power, EAPS saves 4.4%–15.1%, all statistically reliable, and beats FA in 15 of 16 cases.
- Limiting boots to 1% of the nodes per minute cuts EAPS to 0.9–1.8 boots per node per day while it still saves 5.1%–13.4%.
- With GPU-node profiles and flatter power curves (exponent 1.5 or 2.0), EAPS saves 2.9%–8.1% on Polaris and Aurora and beats FA by 0.6%–3.0%.
- Full tables for these checks are in the Supplementary Material (`paper/EAPS_TC_supplement.pdf`), built by `code/make_supplement_tables.py`.
- Across 17 variations of the power and timing assumptions, EAPS saves 1.1%–18.0% with every confidence interval below zero and no reliable increase in waiting time; the savings also hold with a warm-up before each window, with 2,000-job windows, and with Mira's nodes switched in 512-node blocks.
- With GPU-node power profiles anchored on published Polaris measurements (2,200 W busy; idle-to-busy ratio 0.15 or 0.25), EAPS saves 6.9%–7.2% on Polaris and 7.6%–9.7% on Aurora, and still beats FA.
- Capability-scale jobs, up to the full machine, run under the cap at reduced frequency with no violations; EAPS keeps its advantage over FA with them included.
- Without a cap: 0.9%–6.0% less energy than the strongest baseline, and 23%–55% less than EASY with all nodes always on.

**Where the gains come from (85% cap, energy vs. strongest baseline).** FA is frequency-shaped admission, the principle of Etinski et al. (2010) and Kammeyer et al. (2025), reimplemented within the same baseline.

| Configuration                  | Aurora  | Polaris | Mira         | Cooley  |
|--------------------------------|---------|---------|--------------|---------|
| Power-down only                | −4.8%   | −2.3%   | −0.9%        | −1.8%   |
| FA (frequency-shaped admission)| −8.4%   | −4.6%   | −3.1%        | −4.5%   |
| EAPS (both)                    | −13.8%  | −7.3%   | −3.5%        | −6.3%   |
| EAPS vs. FA                    | −5.9%   | −2.8%   | −0.4% (n.s.) | −1.9%   |

**What does not pay off.** Reserving power for the head-of-queue job lengthens mean waits by up to 223% because time limits overestimate runtimes. Even a perfect demand forecast improves power-down by at most 0.5% over the plain break-even rule. Job ordering does not change energy but governs waiting time.

<p align="center">
  <img src="figures/fig_baseline.png" width="60%" alt="Effect of the baseline model"/>
</p>
<p align="center"><sub>Measured savings depend on how the baseline powers nodes down.</sub></p>

<p align="center">
  <img src="figures/fig_energy.png" width="95%" alt="Energy change of EAPS"/>
</p>
<p align="center"><sub>(a) Energy change vs. the strongest baseline; (b) energy by node state.</sub></p>

<p align="center">
  <img src="figures/fig_sensitivity.png" width="95%" alt="Sensitivity"/>
</p>
<p align="center"><sub>Energy change under 17 variations of the power and timing assumptions on each of the four systems (85% cap).</sub></p>

## Reproducing the results

### Full study (Google Colab)

Open the [v2 Colab notebook](https://colab.research.google.com/drive/1wAaVE5B3sWmyAv1qA80JPaR-olffkQLa) (or upload `notebooks/EAPS_v2_run.ipynb` to Colab), choose **Runtime → Run all**, and upload the three ALCF job traces when prompted:

- `ANL-ALCF-DJC-POLARIS_20240101_20241031.csv.gz`
- `ANL-ALCF-DJC-MIRA_20190101_20191231.csv.gz`
- `ANL-ALCF-DJC-COOLEY_20190101_20191231.csv.gz`

It runs every policy with and without the cap, the queue-gated baseline comparison, the sensitivity sweeps, node power noise, warm-up and 2,000-job windows, the forecast comparison, and Mira with 512-node power blocks, then downloads `eaps_v2_results.zip` (unzip into `results/v2/`). The [v2b Colab notebook](https://colab.research.google.com/drive/1qgC5uHvUgm2P7_c92EvDKjh377P0vbLf) (`notebooks/EAPS_v2b_run.ipynb`) repeats the robustness experiments for the final configuration (unzip into `results/v2b/`). The [Aurora Colab notebook](https://colab.research.google.com/drive/1x3Wv5N9LbzDN3ZbPh0NSke6nO9oWLVxF) (`notebooks/EAPS_aurora_run.ipynb`) runs the same study on the ALCF Aurora trace (`ANL-ALCF-DJC-AURORA_20250127_20251231.csv.gz`) and downloads `eaps_aurora_results.zip` (unzip into `results/aurora/`). The [v3 Colab notebook](https://colab.research.google.com/drive/1gRrStxs3l9Os3gO3-uI1mSsHkKfthA40) (`notebooks/EAPS_v3_run.ipynb`) keeps capability-scale jobs (run at reduced frequency) on all four systems and reruns Polaris and Aurora with GPU-node power profiles (unzip into `results/v3/`). The [v4 Colab notebook](https://colab.research.google.com/drive/1O0jauZl4yUGzVTeUICvy9vD5R_2cYp3j) (`notebooks/EAPS_v4_run.ipynb`) runs the final checks on all four systems: steady-state energy per unit of work, head-job reservation delays, correlated power variation, the regime where slowing costs energy, worst-case time limits, and the Aurora forecast comparison (unzip `eaps_v4_results.zip` into `results/v4/`). The [v5 Colab notebook](https://colab.research.google.com/drive/1TmHuLWYqY91vnS12iA04uUbncx_Yl6B-) (`notebooks/EAPS_v5_run.ipynb`) runs the power-cap levels, boot-rate limits and flatter GPU power curves (unzip `eaps_v5_results.zip` into `results/v5/`); then `python code/make_supplement_tables.py results paper/supp_tables.tex` rebuilds the supplementary tables. The earlier notebooks ([scheduling study](https://colab.research.google.com/drive/1_8aFYXYH3f0xCaggTIrmtV_FbTyQibAt), [ablation](https://colab.research.google.com/drive/1ZAy2AIxDlnaIOmJhB40MxMV3mFUdo-Vy)) reproduce the first version of the study, which used the queue-gated baseline.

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
       --machine COOLEY --cap 0.85 --max-windows 40 \
       --policies easy_pd,easy_pd_sjbf,easy_pd_sjbf_dvfs,ea_nores --out results/COOLEY_cap85

# Sensitivity study
python code/ea_powersim.py --trace data/ANL-ALCF-DJC-POLARIS_20240101_20241031.csv.gz \
       --machine POLARIS --cap 0.85 --sweep --sweep2 --sweep3 \
       --policies easy_pd_sjbf,easy_pd_sjbf_dvfs,ea_nores \
       --max-windows 40 --out results/POLARIS_sweep

# Decomposition (one system); ea_nores is the final EAPS configuration
python code/ea_powersim.py --trace data/ANL-ALCF-DJC-COOLEY_20190101_20191231.csv.gz \
       --machine COOLEY --cap 0.85 --max-windows 40 \
       --policies easy_pd_sjbf,easy_pd_sjbf_dvfs,ea_nodvfs_nores,ea_nores --out results/COOLEY_decomp

# Figures and statistics (v2 results)
python code/make_figures_v2.py --v2 results/v2 --v2b results/v2b --v3 results/v3 --out figures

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

A job's runtime at frequency ratio *r* scales as t · (β/r + 1 − β), with β = 0.7 (0.5–0.9 in the sensitivity study) and the frequency exponent fixed at 3. Energy is the power of every node integrated over time, and the cap is checked in every round. No value is scaled or adjusted.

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
  EAPS_revision_run.ipynb         mechanism ablation and sensitivity (Colab)
  EAPS_v2_run.ipynb               v2: corrected baselines, decomposition, robustness (Colab)
  EAPS_v2b_run.ipynb              v2b: robustness of the final configuration (Colab)
  EAPS_aurora_run.ipynb           the full study on the ALCF Aurora trace (Colab)
  EAPS_v3_run.ipynb               v3: capability jobs and GPU-node power profiles (Colab)
  EAPS_v4_run.ipynb               v4: final reviewer checks on all four systems (Colab)
  EAPS_v5_run.ipynb               v5: power-cap levels, boot-rate limits, flatter GPU curves (Colab)
results/                per-window outputs of the main study
results/revision/       mechanism ablation and three-system sensitivity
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
  title   = {{EAPS}: An Energy-Aware Power-State Scheduler for
             Power-Capped High-Performance Computing Systems},
  journal = {IEEE Transactions on Computers},
  note    = {Under review},
  year    = {2026}
}
```

## Acknowledgment

This research is supported in part by the US National Science Foundation under Grant #2441633. It used data generated from resources of the Argonne Leadership Computing Facility, a U.S. Department of Energy Office of Science User Facility supported under Contract DE-AC02-06CH11357.
