# Urban Traffic Simulation and Signal Timing Optimization

Data-driven discrete-event queueing simulation of through-traffic at NGSIM Lankershim Boulevard intersection 2, Los Angeles. Investigate congestion, timing trade-offs and the limits of a simplified traffic model.

## Problem

Fixed signal timings can inefficiently allocate green time under changing demand. Compare a log-informed fixed baseline, optimized fixed timing, queue-based adaptive control and a hypothetical uncontrolled priority intersection. Use actual vehicle detections, not synthetic traffic arrivals.

## Dataset and technology

FHWA NGSIM Lankershim Boulevard, 16 June 2005, 08:30–09:00 PDT. Original archive: [US DOT public dataset](https://data.transportation.gov/d/8ect-6jqj). 1,607,319 source trajectory rows at 10 Hz; 796,692 records in the spatial cache, 1,286 retained detected through-vehicle events. Calibration set 588, validation 348, held-out test 350. Original signal 088 split report and timing sheet are also supplied. See [data documentation](data/README.md).

Python, Pandas, NumPy, Matplotlib, SimPy; Jupyter notebook. No machine learning or unapproved modelling framework.

## Workflow

1. Download/cache and clean observed trajectories; split reused IDs on observation gaps.
2. Extract first intersection entries and detected approach time; estimate free-flow travel time and discharge headways using the calibration period.
3. Evaluate empirical traffic volume, interarrival gaps, speed and delay; compare count dispersion with Poisson assumptions.
4. Construct FIFO discrete-event queue simulation, with actual arrival times and 0.5s controller decisions.
5. Infer a 100s fixed baseline from the calibration signal split logs and calibrate the phase offset.
6. Evaluate 36 fixed-time candidates (35 grid combinations plus baseline) and 27 adaptive candidates on validation only; freeze parameters.
7. Compare policies on held-out test and check vehicle conservation, observed departures, observed approach time and queue proxy.
8. Analyze directional bottlenecks, two actual demand subwindows and ±20% service-headway sensitivity.

## Verified results

The numbers below are from the executed notebook. Waiting is accrued queue time per detected vehicle (including unfinished vehicles until horizon). Queue is sampled at 0.5s. Throughput is a conditional cohort count, not total physical intersection volume.

| Test strategy | Departed / 350 | Mean wait (s) | Mean queue (veh) | Peak queue (veh) | Change in mean wait vs fixed |
|---|---:|---:|---:|---:|---:|
| Uncontrolled priority proxy | 347 | 1.39 | 0.88 | 7 | −85.68% |
| Log-informed fixed baseline | 347 | 9.70 | 7.34 | 29 | reference |
| Optimized fixed | 347 | 8.45 | 6.37 | 38 | −12.88% |
| Queue-based adaptive | 347 | 4.80 | 3.53 | 26 | −50.48% |

All four conserve vehicles (347 modeled releases, 3 still in approach transit). Adaptive mean queue is 51.88% lower than the fixed proxy with equally many departures on the full test. Optimized fixed timing: 75s cycle, 85% of available green allocated to NS (56.95s NS, 10.05s EW, two 4s clearances). Adaptive: 8s minimum green, 60s maximum green and queue difference threshold 4. Baseline cycle 100s, 62.5% NS share and 45s calibrated offset.

**Do not interpret the uncontrolled result as a signal-removal recommendation.** It is a main-road priority proxy on a sample dominated by the arterial and does not model turning conflicts, pedestrians or realistic side-road demand.

### Held-out real-data validation of fixed proxy

| Metric | Value |
|---|---:|
| Observed cohort departures | 345 |
| Simulated departures | 347 |
| Whole-window absolute throughput error | 0.58% |
| 60s-bin departure MAE (last bin 30s) | 10.75 vehicles |
| Departure WAPE | 24.93% |
| Accrued approach-time MAE | 8.44s |
| Observed excess approach delay proxy, mean | 15.82s |
| Simulated mean accrued waiting | 9.70s |
| Observed queue proxy mean | 12.27 vehicles |
| Simulated mean queue | 7.34 vehicles |
| Queue proxy MAE | 5.68 vehicles |

Despite a low whole-window throughput error, time-of-departure and queue agreement are materially weaker. This is not a “99.42% accurate” model. The original proposal's 90% classification accuracy criterion is inapplicable.

### Important findings and limitations

- Only 8 of 350 test vehicles were east/west approaches. Actual recorded straight crossing counts and retained detection counts have different time anchors, so they are not exact retention fractions. Turning traffic was excluded; side visibility was limited.
- Adaptive is better than fixed for full-test aggregate delay; side-road mean wait increases (EB 24.54s, WB 35.23s vs ~0.3s each in the baseline). At the higher-demand 150s subwindow, adaptive releases 104 vs 127 baseline despite lower accrued wait. Never optimize solely on mean delay.
- The original real controller is actuated with protected turning phases; the baseline normalizes split-monitor data into a two-phase fixed proxy. There are no claims of exact controller reproduction or field savings.
- Free-flow and detector geometry are approximations; 230 of 1,286 raw excess values are negative before clipping. The queue validation uses an inferred cohort proxy, not a directly measured physical queue.
- Retrospective completed crossing selection, short historic interval, empty initialization, aggregate discharge headways, no turning/pedestrian/spillback/lane-change/downstream model. Calibration cannot establish safety or generalization.
- Deterministic observed-arrival replay is repeatable. Rather than redundant stochastic replications or artificial traffic generation, the project compares actual demand windows and capacity sensitivity. A 0.5s clock quantizes headways, so reduced headway can leave modeled service unchanged. No synthetic dataset was used.

## Visualizations

![Wait and queue comparison](reports/figures/06_controller_comparison.png)
![Observed vs simulated departures](reports/figures/09_validation.png)
![Directional bottlenecks](reports/figures/08_directional_delay.png)
![Observed queue proxy vs simulated](reports/figures/12_queue_validation.png)

Other figures and CSV results are under reports/.

## Run locally (VS Code)

Use Python 3.12 (verified versions are pinned in requirements.txt). Open the extracted project folder in VS Code and install Python and Jupyter extensions.

Windows PowerShell:

    python -m venv .venv
    .\.venv\Scripts\Activate.ps1
    python -m pip install -r requirements.txt

macOS/Linux:

    python3 -m venv .venv
    source .venv/bin/activate
    python -m pip install -r requirements.txt

Open Traffic_Simulation.ipynb, choose .venv as kernel and click **Run All**. Launch from repo root so relative paths resolve. The first code cell downloads the FHWA archive if the provided cache is absent. For manual download see data/README.md. Internet is needed only when cache is missing.

## Repository structure

- Traffic_Simulation.ipynb — implementation, explanations, actual captured outputs
- requirements.txt and .gitignore
- data/README.md — provenance and download instructions
- data/raw/ — compact genuine source cache and original signal files, excluded from GitHub
- reports/ — 12 figures and result CSVs (arrival events, calibration, optimization, controllers, validation, demand and sensitivity)
- docs/repository_research.md — 7 source and licence audits
- docs/interview_preparation.md — workflow, concepts, Q&A and verified resume content
- docs/verification.md — execution and checks

## References and licensing

Original implementation; seven upstream repositories were reviewed at pinned source revisions, not copied or executed. See [audit](docs/repository_research.md). FHWA/US DOT source data is attributed; upstream software and dataset licences remain their own. Add an appropriate licence for your original code when publishing publicly. Do not present it as independent work until you have run and understood the notebook.
