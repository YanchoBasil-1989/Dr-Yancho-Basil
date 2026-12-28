# psc-edgesim

**A discrete-event simulator for semantic-aware edge computing in public-safety communication networks.**

First responders at an incident scene generate heterogeneous, deadline-bound
tasks: body-cam frames, radio voice clips, wearable vital signs and multimodal
LLM (MLLM) queries. Each task carries a short piece of natural-language context
("officer down", "routine status update"). `psc-edgesim` studies how a network
that *understands* this context should place and schedule tasks across devices,
edge sites and a backhaul-limited cloud, and what it costs to keep sensitive
data encrypted with homomorphic encryption (HE).

Author: Yancho Basil Wiryen (PhD, Applied Computer Science) · License: MIT

![Deadline satisfaction vs load](results/deadline_vs_load.png)

## What is modelled

| Layer | Model |
|---|---|
| Mobility | Random waypoint, 60 responders in a 2 km × 2 km area (1 s steps) |
| Radio access | 2 × 2 grid of sites; per-site shared uplink (FIFO or priority), log-distance path loss + log-normal shadowing, Shannon rate |
| Transport | 1 Gbps inter-site links; degraded **25 Mbps / 100 ms** backhaul to the cloud (typical of a damaged incident-scene network) |
| Compute | 1.5 GHz responder devices, 4-core 3 GHz edge servers, 64-core cloud; non-preemptive FIFO or priority (urgency, deadline) queues |
| Workload | Poisson arrivals; 4 task types with sizes, CPU demand and deadlines (`config.py`) |
| Semantic layer | Context messages with ground-truth urgency (critical / high / routine). Taggers: `keyword` baseline (80 % accurate on the message set, fooled by ambiguous phrases), `oracle` (upper bound, stands in for a perfect MLLM), `none`. Any object with `classify(text) -> int` can be plugged in, and `tagger_latency_s` charges its inference time |
| Privacy | BFV / CKKS cost model **calibrated from my own Raspberry Pi 4 measurements** (TenSEAL, n = 8192): per-ciphertext encrypt/decrypt time, ciphertext expansion and the ≈10× slow-down of encrypted model training (`privacy.py`) |

Policies (`policies.py`): `local`, `nearest_edge`, `cloud`, `greedy`
(minimises estimated completion time, urgency-blind) and `semantic`
(priority queues everywhere; urgent tasks minimise completion time counting
only equal-or-higher-urgency backlog; routine tasks take the feasible option
that least loads the shared edge).

## Quick start

```bash
pip install -r requirements.txt          # numpy, matplotlib, pytest
python -m pytest -q                      # 12 tests
python -c "from psc_edgesim import run; print(run(policy='semantic', arrival_rate=1.4))"

python experiments/run_sweep.py   --seeds 5   # ~4 min on 2 cores
python experiments/run_privacy.py --seeds 5   # ~1 min
python experiments/plot.py                    # figures + markdown tables in results/
```

All runs are deterministic given the seed. Results are reported as mean ± 95 %
confidence interval (Student t) over independent replications, after a 20 s
warm-up.

## Results (5 seeds, 300 s each)

**Experiment 1: load sweep** (`results/sweep_table.md`)

* Static policies collapse early: `nearest_edge` overloads the edge and `cloud`
  saturates the 25 Mbps backhaul at 0.8 tasks/s per responder.
* `greedy` and `semantic` behave the same at light load. Under overload,
  semantic awareness protects life-safety traffic: at λ = 2.0, critical tasks
  meet their deadline **75.1 ± 1.6 %** of the time with the keyword tagger and
  **86.8 ± 1.1 %** with the oracle, versus **51.9 ± 1.6 %** for greedy. The
  price is paid by routine traffic.
* The 12-point gap between the keyword tagger and the oracle measures what better
  context understanding (for example an on-edge MLLM) would be worth, and
  `tagger_latency_s` lets you ask how much inference delay that model can afford.

**Experiment 2: cost of homomorphic encryption** (`results/privacy_table.md`)

![HE overhead](results/he_overhead.png)

* At λ = 0.8, encrypting sensitive tasks lowers deadline satisfaction of MLLM
  queries from 99 % to 60 % (BFV) and 32 % (CKKS). Client-side encryption of
  large payloads competes with local compute, and ciphertext expansion loads
  the uplink.
* The scheduler adapts by keeping small sensitive tasks (vital signs) on the
  device, where no encryption is needed: 95–100 % of them stay local with HE,
  against 18 % without.
* This points to research questions: selective / hybrid HE, offloading the
  encryption itself, and joint privacy-latency placement.

## Repository layout

```
psc_edgesim/
  engine.py      discrete-event core (heap, deterministic tie-breaking)
  resources.py   multi-server queues, FIFO or priority, backlog estimates
  config.py      all parameters and task types (dataclasses)
  semantic.py    context messages, tagger interface, keyword/oracle taggers
  privacy.py     BFV/CKKS cost model calibrated from Raspberry Pi 4 measurements
  policies.py    offloading and scheduling policies
  sim.py         mobility, radio, pipeline (encrypt -> uplink -> route -> compute)
  metrics.py     deadline satisfaction (overall, per class, per type), latency, energy, utilisation
experiments/     reproducible experiment and plotting scripts
tests/           unit and behavioural tests (pytest)
results/         CSVs, figures and tables produced by the scripts
```

## Limitations and next steps

* The radio is an abstraction (one shared channel per site, no interference or
  scheduling at the MAC layer). A next step is coupling with ns-3 / 5G-LENA
  traces or a 5G-NR system-level model.
* The taggers are a keyword baseline and an oracle. The natural extension is a
  real small (M)LLM run on the edge, whose latency and accuracy are measured and
  fed back into the simulator.
* Policies are heuristics. The simulator exposes the state (queues, radio and
  urgency) needed to train learning-based (for example deep RL) resource managers,
  and to compare them with LLM-in-the-loop network controllers.
* Energy accounting covers device compute and transmission, not servers.
