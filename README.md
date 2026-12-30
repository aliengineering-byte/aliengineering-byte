<a href="https://github.com/aliengineering-byte/data-center-cooling/tree/main/rack-cooling-loop"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/rack-dark.svg"><img src="assets/rack-light.svg" width="100%" alt="Ali Tavakoli. Heat transfer and fluid flow. Animated drawing of a server rack with 64 liquid-cooled chips: the pump fails, the hottest chip goes from 77 to 89 °C, and the backup pump starts after two seconds."></picture></a>

<sub>[A rack with 64 liquid-cooled chips](https://github.com/aliengineering-byte/data-center-cooling/tree/main/rack-cooling-loop), simulated and shown in real time. The pump fails, and the backup has to start before the chips pass 95 °C.</sub>

I work on heat transfer and fluid flow, in the lab and in simulation: cooling of chips and data centers, thermal energy storage, turbulence and water.

I am a mechanical engineer by training, first in a class of 116, and now a graduate student in Civil and Environmental Engineering at Rutgers University. There I study how turbulent water shapes melting ice. I have published six journal papers, cited about 180 times. In 2025–26 I also helped to design, weld and assemble the steel bridge of the Rutgers student team.

[LinkedIn](https://www.linkedin.com/in/ali-tavakoli-9a8627182) · [Google Scholar](https://scholar.google.com/citations?user=8afsjxkAAAAJ)

## Projects

<a href="https://github.com/aliengineering-byte/data-center-cooling/tree/main/data-hall-plant"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/data-hall-dark.svg"><img src="assets/data-hall-light.svg" width="418" alt="Cooling plant of a data hall with 1 MW of servers. Electricity for cooling in a year: 2,418 MWh with 45 °F water, 2,088 MWh with 66 °F water, 1,152 MWh with free cooling and 915 MWh with all units on, 62% less."></picture></a> <a href="https://github.com/aliengineering-byte/data-center-cooling/tree/main/rack-cooling-loop"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/chip-dark.svg"><img src="assets/chip-light.svg" width="418" alt="Temperature map of a 1 kW chip on a cold plate. Coolant enters at 40 °C and leaves at 45 °C. The hottest point is at 71 °C."></picture></a>
<a href="https://github.com/aliengineering-byte/data-center-cooling/tree/main/cold-plate-test-bench"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/bench-dark.svg"><img src="assets/bench-light.svg" width="418" alt="Cold plate test on a simulated bench: chip and coolant temperature during five flows, a power step and a pump failure."></picture></a> <a href="https://github.com/NVIDIA/physicsnemo/pull/2506"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/physicsnemo-dark.svg"><img src="assets/physicsnemo-light.svg" width="418" alt="Pull request to NVIDIA PhysicsNeMo: share of samples where the loss reacts to missing water. New loss 85% to 99%, old loss 5% to 43%."></picture></a>

The first three are in [data-center-cooling](https://github.com/aliengineering-byte/data-center-cooling), each with code, results and a short report. The fourth is one of two open pull requests to NVIDIA's [PhysicsNeMo](https://github.com/NVIDIA/physicsnemo): [#2506](https://github.com/NVIDIA/physicsnemo/pull/2506) gives its flood model a loss that closes the water balance, and [#2462](https://github.com/NVIDIA/physicsnemo/pull/2462) lines up the training data with the forecast.

## What I use

**Heat and flow:** OpenFOAM, Ansys Fluent, COMSOL, EnergyPlus<br>
**Structures and drawings:** Abaqus, SolidWorks, AutoCAD, Revit<br>
**Water:** HEC-RAS, HEC-HMS, EPA SWMM<br>
**Data and control:** MATLAB, Simulink, Python, PyTorch<br>
**In the shop:** welding, drilling, grinding, 3D printing

## Papers

- [Physics-based modelling and data-driven optimisation of a latent heat thermal energy storage system with corrugated fins](https://doi.org/10.1016/j.renene.2023.119200). *Renewable Energy*, 2023
- [Using internal sinusoidal fins and phase change material for performance enhancement of thermal energy storage systems](https://doi.org/10.1016/j.renene.2023.01.074). *Renewable Energy*, 2023
- [Numerical simulation of free surface water waves around wavy hydrofoils](https://doi.org/10.1115/1.4063078). *Journal of Fluids Engineering*, 2024
- [Transient thermal impedance of direct-to-chip cold-plate chains](https://doi.org/10.2139/ssrn.7655863). Preprint, 2026

The others are on [Google Scholar](https://scholar.google.com/citations?user=8afsjxkAAAAJ).

## Open source tools

| Tool | What it does |
|---|---|
| [PhaseProbe](https://github.com/aliengineering-byte/phaseprobe) | Finds the point where a simulation changes its behavior and turns it into a test |
| [GaugeMesh](https://github.com/aliengineering-byte/gaugemesh) | Routes requests to models and tools under fixed rules and explains each choice |
| [AgentTX](https://github.com/aliengineering-byte/agenttx) | Lets you inspect, keep or undo what a coding agent changed in a repository |
| [ResiliReplay](https://github.com/aliengineering-byte/resilireplay) | Makes MCP servers fail on purpose and checks that they recover |
| [VerifAxis](https://github.com/aliengineering-byte/verifaxis) | Lets a language model revise an answer until a checker accepts it or the budget ends |

[More about these tools](AEB.md)
