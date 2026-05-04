# RLvsnsga

This project compares two traffic signal control approaches in a SUMO intersection simulation:

- `RL`: a Deep Q-Network (DQN) traffic light controller
- `NSGA-II`: a multi-objective optimizer for fixed signal timings

The simulation measures:

- delay
- queue length
- CO2 emissions
- throughput

## Project Structure

```text
RLvsnsga/
├── control.py                     # Simple fixed-cycle SUMO controller
├── run.py                         # Basic SUMO test runner
├── config.sumocfg                 # SUMO simulation config
├── network.net.xml                # SUMO road network
├── nodes.nod.xml                  # SUMO nodes
├── edges.edg.xml                  # SUMO edges
├── model/
│   ├── traffic_signal_rl.py       # DQN-based RL controller
│   └── nsga_controller.py         # NSGA-II optimization
├── routes/
│   ├── routes.lowrou.xml          # Low traffic demand
│   ├── routes.medrou.xml          # Medium traffic demand
│   ├── routes.highrou.xml         # High traffic demand
│   └── routes.roboustrou.xml      # Mixed / changing demand
└── results.csv                    # Saved experiment results
```

## Requirements

Install:

- Python 3.10+
- [SUMO](https://www.eclipse.org/sumo/)
- Python packages:
  - `traci`
  - `numpy`
  - `torch`
  - `pymoo`

Example:

```bash
pip install numpy torch pymoo traci
```

You also need SUMO available in your system path so commands like `sumo` and `sumo-gui` work.

## Scenario Configuration

The active route file is controlled by [`config.sumocfg`](/d:/project/RLvsnsga/config.sumocfg:1).

Right now it points to:

```xml
<route-files value="routes/routes.roboustrou.xml"/>
```

To test another traffic level, change it to one of:

- `routes/routes.lowrou.xml`
- `routes/routes.medrou.xml`
- `routes/routes.highrou.xml`
- `routes/routes.roboustrou.xml`

## How to Run

### 1. Basic SUMO test

```bash
python run.py
```

This opens `sumo-gui`, steps the simulation, switches traffic phases every 50 steps, and prints queue values.

### 2. Fixed-cycle baseline

```bash
python control.py
```

This runs a simple hand-coded controller and prints average waiting time and average queue length.

### 3. Reinforcement Learning controller

```bash
python model/traffic_signal_rl.py
```

What it does:

- starts a SUMO simulation
- observes vehicle counts on incoming edges
- chooses one of 4 traffic light phases
- trains a DQN agent over 50 episodes
- saves the final metrics to `results.csv`

### 4. NSGA-II optimization

```bash
python model/nsga_controller.py
```

What it does:

- optimizes 4 green-time values
- minimizes delay, queue, and CO2
- maximizes throughput
- prints Pareto-optimal timing solutions
- saves the best-delay solution to `results.csv`

## Traffic Scenarios

The route files represent different traffic demand patterns:

- `lowrou`: 80 vehicles per direction over the simulation
- `medrou`: 140 vehicles per direction
- `highrou`: 200 vehicles per direction
- `roboustrou`: lower traffic in the first half, heavier traffic in the second half

## Output

Results are appended to `results.csv` with columns:

```text
Scenario, Algorithm, Delay, Queue, CO2, Throughput
```

## Notes

- `traffic_signal_rl.py` currently uses `sumo-gui`, which is useful for visualization but slower than `sumo`.
- `nsga_controller.py` uses `sumo` for faster optimization runs.
- The RL script currently saves the scenario label as `roboust`, which appears to be intended to mean `robust`.
- To make fair comparisons, run both methods on the same route file in `config.sumocfg`.

## Summary

This repository is a small research-style comparison between learning-based and evolutionary traffic signal control in SUMO. It can be used to test how RL and NSGA-II behave under different traffic loads on the same single-intersection network.
# RL-Vs-NSGA-II
