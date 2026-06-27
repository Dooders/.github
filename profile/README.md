# Overview

Welcome to **Dooders**, an open-source project researching the emergence of intelligent agents within a computational model of reality. Its mission is to advance the understanding of agency through continuous exploration and experimentation — studying how simple agents, placed under real selection pressure inside simulated worlds, develop increasingly capable and adaptive behavior.

Most of this work is led by [Chris Mangum](https://csmangum.github.io/) and lives in the open, with [AgentFarm](https://github.com/Dooders/AgentFarm) serving as the flagship experimental platform.

  *All research and development is in the early stages.*

## Research Focus

- **Emergent agency & multi-agent systems** — how populations of interacting agents discover niches, cooperate, and develop higher levels of causal control over their environment.
- **Neuroevolution & reinforcement learning** — evolving heritable hyperparameter genomes and decision policies, and probing when learning beats its own initialization.
- **Complex adaptive systems** — treating simulation as a microscope, measuring fitness, selection, and inheritance with paired seeds, confidence intervals, and robustness gates.

## Flagship Platform — AgentFarm

[AgentFarm](https://github.com/Dooders/AgentFarm) is a Python-first platform for agent-based simulation, reinforcement learning, and emergent-behavior research:

- Multi-agent simulations with configurable genomes, actions, and spatial indexing
- An experiment runner with SQLite-backed metrics and an analysis pipeline
- A decision stack spanning DQN, distillation, and neuroevolution experiments
- REST/WebSocket API and structured logging, all wrapped in a documented, reproducible workflow

Docs: [dooders.github.io/AgentFarm](https://dooders.github.io/AgentFarm/)

## Recent Progress

Selected results from the AgentFarm [research devlog](https://dooders.github.io/AgentFarm/research/devlog/):

- [The transferable-signal gate: do learned policies beat their own init?](https://dooders.github.io/AgentFarm/research/devlog/2026-06-20-transferable-signal-budget/) — paired held-out rollouts show a modest but robust early-age decision-quality signal worth inheriting.
- [When every agent has a different goal](https://dooders.github.io/AgentFarm/research/devlog/2026-06-09-every-agent-a-different-goal/) — making the reward function itself a per-agent, heritable trait; un-curated objective diversity measurably lowers collective fitness across 20 paired seeds.
- [Are we measuring at the wrong level?](https://dooders.github.io/AgentFarm/research/devlog/2026-06-04-are-we-measuring-at-the-wrong-level/) — re-scoring a 36-run inheritance A/B at the newborn level reveals small robust behavioral shifts, while the population-level null held.

## Ongoing Development

- Research platform for multi-agent systems with [AgentFarm](https://github.com/Dooders/AgentFarm).
- A modular, pluggable memory backend for AI agents with [AgentMemory](https://github.com/Dooders/AgentMemory).
- Modeling a biological cell with [Pyology](https://github.com/Dooders/Pyology).
- Exploring the Agent and Arena relationship with [Dooders](https://github.com/Dooders/Dooders).

## Earlier Experiments

Foundational and exploratory projects that informed the current work:

- Representation and meaning preservation in agent memory with [AgentMeaning](https://github.com/Dooders/AgentMeaning).
- Physics-inspired universes with [Fizicks](https://github.com/Dooders/Fizicks).
- A temporal simulation engine with [TimeBandit](https://github.com/Dooders/TimeBandit).
- Evolutionary algorithms with [ContinuousEvolution](https://github.com/Dooders/ContinuousEvolution).
- Autonomous and independent agents with [AnarchyGraph](https://github.com/Dooders/AnarchyGraph).

## Research & Writing

- **Devlog:** build notes, design decisions, and experiment outcomes — [dooders.github.io/AgentFarm/research/devlog](https://dooders.github.io/AgentFarm/research/devlog/)
- **Researcher:** [Chris Mangum — Independent Researcher](https://csmangum.github.io/)

## Contributing

Any contributions are welcome! Whether it's bug fixes, new features, or improving documentation, your help is appreciated. Please refer to the CONTRIBUTING.md file in each project repository for guidelines on how to contribute. Or see the general version [here](https://github.com/Dooders/.github/blob/main/CONTRIBUTING.md)

## Contact

For any inquiries or further information, please contact at doodersai@gmail.com.

## License

All projects under the Dooders organization are open-source. See the LICENSE file in each repository for the specific license and more details.
