# Wumpus World Intelligent Agent

## A Hybrid Reasoning and Planning Approach with Z3 SMT Solver and A\* Search

An Artificial Intelligence project that implements an agent for the
partially observable Wumpus World. The agent combines propositional
reasoning with the **Z3 SMT Solver** and orientation-aware **A\*** path
planning.

## Project overview

The agent receives only local percepts from the environment and
maintains a knowledge base about possible hazards. It uses Z3 to check
whether propositions about cells are logically entailed by the
observations collected so far. For navigation, it applies A\* search
over states of the form `(x, y, direction)`, so the plan accounts for
both movement and orientation.

When a provably safe unexplored cell is available, the agent prioritizes
safe exploration. If safe exploration is unavailable, it can consider a
bounded-risk frontier or retreat. When the gold is found, the agent
plans a return to the starting cell and exits.

## Main features

- **Partially observable environment:** the agent acts on percepts
  such as `Stench`, `Breeze`, `Glitter`, `Bump`, and `Scream`.
- **Symbolic knowledge representation:** Boolean variables represent
  whether a cell contains a pit or the Wumpus.
- **Z3-based inference:** world constraints and percept-derived
  constraints are checked using satisfiability queries and proof by
  contradiction.
- **Orientation-aware A\*:** the search state includes position and
  direction, allowing turns to contribute to route cost.
- **Hazard handling:** the agent tracks arrow usage and shot outcomes,
  and can reason about candidate Wumpus locations.
- **Risk-aware fallback:** risk scores are used as heuristic rankings
  when no provably safe frontier is available. They are **not
  calibrated probabilities**.
- **Verification and evaluation:** focused tests, a reproducible
  diagnostic episode, and a multi-grid benchmark are included in the
  notebook.

## Repository contents

```text
.
└── README.md
└── Wumpus_World_Z3_AStar.ipynb
```

The notebook contains the environment, knowledge base, agent, tests,
diagnostic trace, benchmark implementation, recorded results, plots, and
discussion of limitations.

## Requirements

Python 3.9 or later is recommended.

Install the required packages:

```bash
python -m pip install z3-solver numpy matplotlib jupyter
```

The implementation also uses Python standard-library modules including
`time`, `random`, `enum`, `dataclasses`, `typing`, `heapq`, and
`unittest.mock`.

## How to run

1.  Clone or download this project.

2.  Install the dependencies listed above.

3.  Start Jupyter:

    ```bash
    jupyter notebook
    ```

4.  Open `Wumpus_World_Z3_AStar.ipynb`.

5.  Run the notebook from top to bottom.

The notebook defines the environment and agent, executes focused tests,
runs a fixed diagnostic episode, and executes the benchmark.

> **Reproducibility note:** The benchmark is configured for 100 episodes
> on each of the 4×4, 6×6, and 8×8 grids, with pit probability `0.15`
> and a deterministic seed schedule. Running the benchmark again may
> produce slightly different timing measurements because execution time
> depends on the machine and runtime environment.

## Agent architecture

The implementation is organized into three main components:

### 1. `WumpusEnvironment`

Manages the world state, percept generation, action execution, scoring,
and rendering. The agent does not receive direct access to hidden hazard
locations during normal decision-making.

### 2. `Z3KnowledgeBase`

Encodes propositions for pits and the Wumpus, applies the world axioms,
incorporates percept information, and checks entailment. Safety
deductions are based on logical constraints; uncertain cells may remain
unresolved.

### 3. `LogicalWumpusAgent`

Chooses actions according to a decision hierarchy:

1.  Grab the gold when glitter is perceived and plan a return to the
    start.
2.  Explore a provably safe, unvisited cell using A\*.
3.  Consider eliminating the Wumpus when the available evidence and
    arrow make a shot plan possible.
4.  If safe exploration is blocked, evaluate frontier risk and either
    explore within the configured threshold or retreat.

A\* searches over `(x, y, direction)` states, rather than position
alone, so the agent's orientation is part of the planning problem.

## Tests

The notebook includes focused tests for:

- Heuristic risk estimation when Breeze observations overlap.
- Marking visited cells as safe in the Z3 knowledge base.
- Arrow path and outcome management.
- Processing an arrow outcome only once.
- A\* path selection and heuristic behavior.
- Synchronization of the agent's internal direction after fallback
  actions.
- Frontier tie-breaking.
- Measurement of agent decision time.

Run the notebook cells in order so that the required classes and
functions are defined before the test cells.

A passing focused test validates the behavior asserted by that test; it
does not prove that the agent is optimal or guaranteed to win every
world.

## Recorded benchmark results

The notebook includes recorded results from 100 episodes per grid size
(300 episodes total).

| Grid size | Win rate | Survival rate | Wumpus kill rate | Mean score | Mean steps | Mean agent time |
| --------- | -------: | ------------: | ---------------: | ---------: | ---------: | --------------: |
| 4×4       |    73.0% |         75.0% |            24.0% |      460.2 |       17.1 |         5.42 ms |
| 6×6       |    57.0% |         58.0% |            16.0% |      124.9 |       23.4 |        11.76 ms |
| 8×8       |    45.0% |         45.0% |            20.0% |     −139.8 |       37.9 |        34.03 ms |

### Interpretation

- In the recorded experiments, win rate decreases as grid size
  increases.
- Mean decision time increases with grid size.
- Survival does not necessarily mean victory: an episode can end in a
  rational retreat or timeout without retrieving the gold.
- The reported decision time measures the agent's decision-making call
  (`agent.act(percept)`), not the entire environment simulation loop.

These are the values recorded in the notebook. They should not be
interpreted as a guarantee of performance on every random seed or on a
different machine.

## Diagnostic episode and known limitations

The notebook deliberately retains a fixed **5×5, seed-42** diagnostic
episode that ends in a hazard encounter. It is included to show a
concrete limitation of decision-making under partial observability, not
as a successful demonstration.

In that trace, two frontier cells receive the same heuristic risk score
(`0.5`). Given the percept history available to the agent, the current
risk policy cannot distinguish the two candidates. The hidden world is
inspected only after the decision for offline diagnosis; it is not
information available to the agent.

Other limitations discussed in the notebook:

1.  Partial observability can leave the agent without a provably safe
    move.
2.  The risk estimator and frontier tie-breaker are heuristic; their
    scores are not statistically calibrated hazard probabilities.
3.  The benchmark covers three grid sizes and 100 episodes per size.
    More seeds, confidence intervals, and comparisons with clearly
    specified baselines would strengthen the evaluation.
4.  The diagnostic failure should be reported transparently and should
    not be replaced with a successful episode when discussing the
    benchmark.

## Conclusion

This project demonstrates an integrated AI pipeline that combines
symbolic knowledge representation, SMT-based inference, and heuristic
path planning in a partially observable environment. Its tests and
multi-grid benchmark provide evidence about selected implementation
properties and observed performance, while the diagnostic case and
limitations make clear that the agent is not guaranteed to find the gold
safely in every world.
