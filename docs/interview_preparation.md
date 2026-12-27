# Internship CV and interview preparation

## Repository identity
- Name: traffic-simulation-signal-optimization
- Description: Real-data discrete-event traffic simulation in Python/SimPy; compare signal controllers and validate through-traffic performance using FHWA NGSIM observations.
- Topics: python, simpy, numpy, pandas, matplotlib, discrete-event-simulation, operations-research, queueing-theory, traffic-simulation, signal-optimization, industrial-engineering, transportation, ngsim, data-analysis.
- Upload: notebook, README.md, requirements.txt, .gitignore, data/README.md, reports/, docs/.
- Exclude: data/raw/, original large archive, .venv/, __pycache__/, .ipynb_checkpoints/. The notebook auto-downloads the original when required. Do not add unrequested ML libraries, or claim you trained a model.

## CV content (verified outcomes; approximate 100–115 characters each)

**Urban Traffic Simulation | Discrete-Event Modelling and Signal Optimization**

Developed a **data-driven SimPy intersection model** to evaluate and optimize signal control using FHWA NGSIM data.

- Processed **1.61M trajectory records** into **1,286 observed through-vehicle events** using spatial and temporal filters.
- Evaluated **four control strategies** and **63 timing configurations** using chronological calibration and validation.
- Reduced simulated mean wait by **50.48%** and mean queue by **51.88%** with adaptive versus fixed signal control.
- Validated **350 held-out arrivals** with **0.58% total throughput error** and **24.93% minute-level WAPE**.

Use “simulated” explicitly; these are model-based gains on a through-traffic cohort, not real field improvements. The underlying 1.61M frames are not 1.61M vehicles. Do not hide the minute-level WAPE, sparse side traffic or the uncontrolled result if asked. Rerun and understand every cell before asserting ownership.

## One-minute project explanation

I used the public 2005 FHWA NGSIM trajectories and actual signal split monitor logs to study a simplified junction. I first extracted approach detections and through crossings, calibrated geometry and discharge headways from the first 15 min, and reserved the last 7.5 min for testing. I implemented event-scheduled arrivals and FIFO queues in SimPy, a fixed reference derived from signal logs, an adaptive queue threshold controller and a conservative priority benchmark. I tuned 63 fixed/adaptive candidates on the validation interval, then compared the same held-out 350 detected arrivals. Adaptive wait declined from 9.70 to 4.80 s and average queue from 7.34 to 3.53 against fixed. The baseline had 0.58% total departure error but 24.93% minute WAPE and 8.44s approach-time MAE: gross throughput alone is not enough for validation. The sample is heavily arterial-biased (only eight held-out side-road arrivals), so these are conditional model outcomes, not field recommendations.

## Technical topics actually implemented

- Real-data ingestion and caching (Python standard library, Pandas); frame/timestamp cleaning, track reconstruction, spatial and movement filtering.
- Descriptive EDA: direction/movement counts, 60-second arrivals, histograms, variance/mean dispersion, speed distributions; no assumption of homogeneous Poisson arrival.
- Probability concepts: empirical arrival-gap distribution, Poisson count dispersion, moving-speed quantile.
- Queueing: FIFO, arrival and service rates, aggregate headway, effective saturation capacity, queue buildup, cohort throughput, time-sampled queue length.
- SimPy discrete-event vehicle processes, timed controller decisions, phase groups, clearance, gap-priority rule, queue-triggered adaptive control.
- Chronological calibration/validation/test; baseline calibration, bounded systematic parameter search and minimum green constraints; evaluation on identical recorded arrivals.
- Vehicle conservation, red-phase/FIFO assertions, conflict group/clearance checks, incomplete vehicles, accrued wait and approach time, MAE, WAPE, relative reductions.
- Scenario analysis on actual subwindows, capacity sensitivity, bottleneck analysis; CSV export and Matplotlib figures.

## What to learn before an interview

1. Python functions, dictionaries, deque, loops, assertions and Pandas filtering/groupby/merge.
2. SimPy Environment, process, yield timeout, and why arrival events are exact but decision clock is discretized.
3. Why flows and service capacity matter: arrival rate lambda, service rate mu, saturation headway h, nominal 3600/h veh/h green, effective capacity under green share g/C.
4. Difference between Poisson counts and exponential interarrival times; why platoons/nonstationary flows violate homogeneous assumptions.
5. Queue waiting vs free-flow travel vs approach time, interval censoring, FIFO and vehicle conservation.
6. Signal phases, clearance, queue imbalance, min/max greens, grid search and fair policy comparison.
7. Why chronological splits and conditional cohort selection differ from independent random sampling.
8. MAE, WAPE, aggregate throughput error, and why low aggregate error cannot imply high temporal fidelity.

## Questions and answers

**1. What real problem is solved?** Estimate congestion and compare interpretable traffic-control policies on recorded demand, using operational metrics. It is a decision-support experiment, not a deployed controller.

**2. Why SimPy rather than SUMO?** SimPy permits a transparent, lightweight queueing model whose event logic is easy to defend. SUMO would provide more realistic vehicle dynamics, turning movements and network spillback. The latter is not implemented.

**3. What is a discrete-event simulation?** State changes at scheduled vehicle-arrival or controller events. SimPy schedules actual timestamps; the controller ticks every 0.5 seconds, so this is a hybrid event/decision-clock approximation.

**4. What is the source?** FHWA NGSIM Lankershim, June 16, 2005. 10 Hz trajectories, 30-min target window, 1,607,319 original rows. Data are real, and a local spatial cache contains 796,692 records. Signal monitor RSM088 supplies the actual 100s cycle.

**5. What is the analysis unit?** A completed through trajectory with a visible approach detection. A recorded frame is not a vehicle. IDs are reused, so split trajectories at >2s time gaps; this is heuristic. The final set has 1,286 detected events.

**6. Why exclude turning vehicles?** Opposing through traffic can be served together under simplified groups. Left turns can conflict, so the two-group representation is not valid for them. This restricts generalization.

**7. How did you define arrivals?** Observe the first suitable approach point in a calibration-derived detector window and add estimated free-flow travel time. This is a retrospective cohort, not an independent roadside detector count. Some cameras have poor side-road coverage.

**8. Why Poisson?** It is a standard count-process assumption where the mean equals variance and gaps are exponential. I did not force it: measured 60s dispersion and empirical gaps, then replayed actual detections. No generated traffic dataset.

**9. What is service headway?** Time between equivalent same-direction releases. Estimate median short (0.2–4s) calibration crossing gaps. North/south 1s aggregate, east 2.1s, west assumed 2s due sparse samples. Aggregates approximate several parallel lanes, not one lane saturation.

**10. What are signal phases?** NS and EW through groups; four seconds of no release during transition. Baseline 100s cycle, derived share 62.5%; real monitor has protected and varying phases, so this is not exact reproduction.

**11. How does adaptive control work?** At least 8s green, then switch when opposing queue is at least current queue plus 4 vehicles, or after max 60s. A 4s clearance separates groups. This is an interpretable rule, not reinforcement learning.

**12. What is the uncontrolled rule?** Main-road priority with simultaneous compatible NS releases, side release only if no main queue and 4s since last main release; side release occupies a simplified conflict zone for 3s. It is a hypothetical model, not observed unregulated behavior.

**13. How did you optimize?** 36 fixed candidates and 27 adaptive candidates on validation only. Minimize accrued mean wait while retaining at least baseline departures minus one, and require at least 10s fixed green for each group. Simulation uses equal inputs across controllers.

**14. Why accrued wait?** Mean wait among departed vehicles falsely rewards strategies that leave the longest-waiting vehicles behind. Include all detected vehicles, censor at window end, and separately report those remaining in queue or transit.

**15. What was the test result?** Test 350 detections; baseline, optimized and adaptive each release 347, with 3 in transit. Mean wait baseline 9.70s, optimized 8.45s, adaptive 4.80s. Adaptive queue 3.53 vs 7.34. Uncontrolled 1.39s, conditional on the arterial-biased sample.

**16. Why is uncontrolled better?** Almost all retained arrivals follow NS, and the gap-priority rule allows continuous main discharge rather than stopping it for lightly represented side roads. Real turning/pedestrian conflicts and complete side-road demand were excluded. Therefore signal removal cannot be justified. This is a useful caution, not a model victory.

**17. How did validation work?** First 900s calibration, next 450s tuning, final 450s test; split detector times chronologically. Baseline simulated 347 crossings vs 345 observed, 0.58% total error. 60s-bin WAPE 24.93%, approach-time MAE 8.44s, inferred queue MAE 5.68 vehicles. Real timing fidelity remains limited.

**18. How do you calculate WAPE?** 100 × sum absolute bin errors / sum observed bin counts. The last bin is 30s. Unlike whole-window error, positive and negative bin discrepancies cannot cancel.

**19. What is vehicle conservation?** Detected cohort total = released + queued + still in pre-queue transit. Every controller passed. This is an invariant, not predictive accuracy.

**20. What was the bottleneck / trade-off?** Northbound waiting dominated baseline; side-road waiting rose under the optimized/adaptive schedules. At a higher-demand 150s subwindow adaptive released 104 vs baseline 127. The lower average wait did not guarantee throughput or fairness.

**21. How do you verify the implementation?** Unit tests for FIFO, no red releases, pending transit, vehicle conservation; runtime assertions that no incompatible groups release together and group change has clearance. All code cells ran sequentially and actual results were saved. This does not validate driver safety.

**22. Why not 90% accuracy?** This is simulation, not classification. Low total throughput error alone is insufficient; interval WAPE and approach MAE show weaknesses.

**23. Why no 30 random replications?** The real-arrival replay and service headways are deterministic. Repeating an identical run is not independent evidence; instead evaluate real demand windows and ±20% capacity sensitivity. A stochastic extension would require an empirically justified arrival/service process.

**24. What would you do next?** Collect complete upstream counts and turn movements, real per-phase interval logs, independent observation days and queue measurements; model pedestrians, lane changes and network spillback; validate and enforce fairness before traffic-engineering recommendations.

## Practical inputs and outputs

An input event is one vehicle UID, direction, detected time, estimated free-flow duration and queue-ready timestamp; the observed crossing time is evaluation evidence, not an input to the controller. A fixed configuration includes cycle seconds, NS share, offset and clearance. An adaptive configuration includes minimum/maximum green and queue threshold. Output contains simulated release time (blank if unfinished), accrued wait, throughput, queue time series, conservation and directional performance.
