# Reference repository implementation and licence audit

Seven public repositories inspected 27 December 2026. The links below point to the actual source snapshots retrieved through GitHub's API and raw content endpoints. This is a source-level review, not a claim that the reference projects were run or their results independently reproduced. Their data, code, graphics and assets were **not copied**. The simulation in this project was implemented independently from conventional queueing and signal-control principles.

## 1. AgniprabhaGanguly/Traffic-Light-Simulation

- [Repository](https://github.com/AgniprabhaGanguly/Traffic-Light-Simulation)
- Revision: aec270864b55677aadffeaae50210d4bfca502ae
- Inspected [intersection.py](https://github.com/AgniprabhaGanguly/Traffic-Light-Simulation/blob/aec270864b55677aadffeaae50210d4bfca502ae/Models/intersection.py), [vehicles.py](https://github.com/AgniprabhaGanguly/Traffic-Light-Simulation/blob/aec270864b55677aadffeaae50210d4bfca502ae/Models/vehicles.py), main.py and README.
- Actual implementation: four SimPy Resources, directional queues, five-unit green quantum in round-robin order, priority-aware scheduling, per-vehicle crossing and waiting timestamps.
- Data and preprocessing: main.py supplies six predefined vehicles to a 20-unit simulation, not measured traffic. No raw-data cleaning.
- Evaluation/results: prints completion and waiting times; no reported real-data validation or independently benchmarked performance.
- Licence: README explicitly states none is specified; GitHub licence metadata and root tree agree. No code reuse.
- Applicable practice: separate arrival, service and controller events. Improvement: replay recorded arrivals and distinguish unserved vehicles.

## 2. vlawoltz/traffic-lights

- [Repository](https://github.com/vlawoltz/traffic-lights)
- Revision: 5b660347ff0d2240d80a8719675c0acac1839463
- Inspected [intersection.py](https://github.com/vlawoltz/traffic-lights/blob/5b660347ff0d2240d80a8719675c0acac1839463/sim/intersection.py), [traffic_patterns.py](https://github.com/vlawoltz/traffic-lights/blob/5b660347ff0d2240d80a8719675c0acac1839463/sim/traffic_patterns.py), basic_fourway_intersection.py, metrics.py, tests/test_dynamic_simulation.py, tests/test.csv and README.
- Implementation: configurable green/yellow cycles, FIFO lane queues, exponential interarrival gaps using inverse arrival rate, time-of-day rate multipliers and seeded NumPy random stream.
- Data/preprocessing: configured rates and a small test fixture, not genuine field trajectories.
- Evaluation/results: queue/wait/throughput metrics; tests assert exponential scale under varying traffic rate. No independent field error or numerical benchmark shown in reviewed README.
- Licence: README claims MIT, but no dedicated licence file and API licence is null. Treat licence scope as uncertain; no copying.
- Practice: test arrival assumptions, parameterize phases, export measurements. Improvement: estimate observed dispersion and avoid assuming Poisson where unsupported.

## 3. joelaguzar/traffic-light-simulation

- [Repository](https://github.com/joelaguzar/traffic-light-simulation)
- Revision: 514bfb0737c6a6ec384bf25ff06953a914eb926a
- Inspected [src/simulation.py](https://github.com/joelaguzar/traffic-light-simulation/blob/514bfb0737c6a6ec384bf25ff06953a914eb926a/src/simulation.py), src/config.py, src/traffic_light.py, src/vehicle.py, src/data_collector.py and README.
- Implementation: SimPy green/yellow phases, two parallel lanes per direction, FIFO queue, exponential arrivals, reaction/headway delays, per-lane release processes and periodic queue monitoring.
- Data/preprocessing: configured synthetic traffic levels (5, 10, 20 veh/min per lane); scenario configurations use 30, 45 and 60s green durations. No external dataset preprocessing.
- Evaluation/results: CSV export of per-departure wait, arrivals, departures, max queues, charts. Code computes completed-vehicle wait; no committed numerical field-validation results found in reviewed files.
- Licence: no root licence file and GitHub licence metadata null; no code reuse.
- Practice: export per-vehicle and summary metrics alongside queue time series. Improvement: include incomplete vehicles and observed traffic in performance measures.

## 4. noahetaylor/traffic-controller

- [Repository](https://github.com/noahetaylor/traffic-controller)
- Revision: ff66ad894ae41235303c2da28e82363a9541d553
- Inspected [scripts/extract_intersection.py](https://github.com/noahetaylor/traffic-controller/blob/ff66ad894ae41235303c2da28e82363a9541d553/scripts/extract_intersection.py), [scripts/actuated.py](https://github.com/noahetaylor/traffic-controller/blob/ff66ad894ae41235303c2da28e82363a9541d553/scripts/actuated.py), scripts/baseline.py, scripts/demand_sweep.py, data/don_mills_lawrence_raw.csv, [outputs/demand_sweep_results.csv](https://github.com/noahetaylor/traffic-controller/blob/ff66ad894ae41235303c2da28e82363a9541d553/outputs/demand_sweep_results.csv), README.
- Implementation: Toronto intersection turning-movement counts, filter by count ID or centreline and latest date; construct SUMO demand. Compare fixed-time, bounded gap-actuated and DQN policies with matched signal structures and repeated seeds.
- Data/preprocessing: real Toronto 15-minute turning-movement counts under Toronto Open Government Licence (as described by upstream README); raw CSV inspected. 
- Evaluation/results: README reports mean ± SD over five SUMO seeds; at selected midday demand DQN wait 7.32s vs 12.67s fixed, morning 28.57s vs 20.18s fixed. CSV demand sweep reports that DQN loses at all but lowest scale; author warns sweep may contain an unresolved issue. These are upstream-reported, not independently reproduced.
- Licence: data licence stated, no separate software licence file found; GitHub metadata null. No code or data reused.
- Practice: compare controllers on identical demand, calibrate baseline, retain negative outcomes. Improvement: keep methods interpretable, use disjoint chronological tuning/testing, report explicitly what comparison misses.

## 5. mihir-m-gandhi/Basic-Traffic-Intersection-Simulation

- [Repository](https://github.com/mihir-m-gandhi/Basic-Traffic-Intersection-Simulation)
- Revision: 2ad7eeb1d3dec17d7726ebbeb00a625189ffa53e
- Inspected [simulation.py](https://github.com/mihir-m-gandhi/Basic-Traffic-Intersection-Simulation/blob/2ad7eeb1d3dec17d7726ebbeb00a625189ffa53e/simulation.py), README and LICENSE.
- Implementation: Pygame vehicle objects, sprite positions, stoplines, moving gaps, fixed green/yellow timers and sequential signals; randint selects vehicle class, lane and direction.
- Data/preprocessing: internally generated vehicle mix; no external source or preprocessing.
- Evaluation/results: animation and demonstration GIF, no numerical validation.
- Licence: MIT licence file confirmed.
- Practice: explicit stoplines and phase states. Our implementation uses trajectory-derived geometry and quantitative outputs, no Pygame or copied graphics/code.

## 6. eclipse-sumo/sumo

- [Repository](https://github.com/eclipse-sumo/sumo)
- Revision: 82ccecb8bcffde1c7af523a77c9fd25f7834f5db (API tree was truncated due to repository size; targeted files fetched directly)
- Inspected [MSActuatedTrafficLightLogic.cpp](https://github.com/eclipse-sumo/sumo/blob/82ccecb8bcffde1c7af523a77c9fd25f7834f5db/src/microsim/traffic_lights/MSActuatedTrafficLightLogic.cpp), [MSSimpleTrafficLightLogic.cpp](https://github.com/eclipse-sumo/sumo/blob/82ccecb8bcffde1c7af523a77c9fd25f7834f5db/src/microsim/traffic_lights/MSSimpleTrafficLightLogic.cpp), docs/web/docs/Simulation/Traffic_Lights.md, README and LICENSE.
- Implementation: fixed phase scheduling; actuated logic reads detector gaps/max-gap parameters, builds loop-detector associations and uses minimum/maximum phase timings and link compatibility checks. 
- Data/preprocessing: simulator supports road networks, routes and demand files; no single dataset is intrinsic to these controller files.
- Evaluation/results: framework rather than one experiment; no transferable accuracy or waiting-time outcome in inspected controller files.
- Licence: root EPL-2.0; C++ header explicitly identifies EPL-2.0 OR GPL-2.0-or-later secondary licensing subject to conditions. No code reuse.
- Practice: enforce transition clearance, keep detector and control concepts separate. Improvement: transparent simplified SimPy model sized for learning, explicitly acknowledge no microsimulation fidelity.

## 7. LucasAlegre/sumo-rl

- [Repository](https://github.com/LucasAlegre/sumo-rl)
- Revision: 86f0fc41401eeca724b2e8878f5020dc6d70c9b4
- Inspected [traffic_signal.py](https://github.com/LucasAlegre/sumo-rl/blob/86f0fc41401eeca724b2e8878f5020dc6d70c9b4/sumo_rl/environment/traffic_signal.py), env.py, experiments/ql_2way-single-intersection.py, README and LICENSE.
- Implementation: SUMO/TraCI signal observations include phase, min-green indicator, normalized lane density and queue; discrete phase selection, generated yellow transitions, optional maximum green and waiting-time/queue rewards.
- Data/preprocessing: explicit network/route inputs; README links RESCO maps/route files and benchmark paper. Queue density uses halting vehicle counts relative to lane capacity.
- Evaluation/results: example scripts collect experimental metrics; upstream links the separate RESCO benchmark results rather than a single universal accuracy figure. No reference results reproduced here.
- Licence: MIT licence file confirmed.
- Practice: evaluate consistent action constraints and queue/delay measures; we do not use RL, Gymnasium, SUMO or TraCI. Our adaptive controller is a deterministic queue rule.

## Synthesis

Independent implementation uses only approved Python, NumPy, Pandas, Matplotlib, and SimPy plus Python standard-library file/collection functionality and Jupyter infrastructure. No source code or third-party assets are distributed in this package. The most useful reference ideas are fixed/adaptive policy comparability, explicit phase state and clearance, FIFO queues, transparent per-vehicle event accounting, parameter sweeps and rigorous reporting of failures. Real-data validation and side-road coverage analysis are particular strengths relative to synthetic-only simulations. The simplified model is not more physically faithful than SUMO.
