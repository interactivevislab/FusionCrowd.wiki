This is the main project, containing the library itself. If you want to use the library in your project, it is enough to build only this project.


## Simulation loop
Simulation is a discrete in time process and is calculated step by step. No significant work can be done outside of the step. Simulation is controlled by [Simulator](https://github.com/itmo-escience/FusionCrowd/wiki/Simulator). Simulation steps goes as follows:
- [Strategy Components](https://github.com/itmo-escience/FusionCrowd/wiki/Strategy-Components) are called to check if it is time to update a goal for controlled agents. There may be no strategies in the simulator, in which case agents are controlled from external app directly.
- [Tactic Components](https://github.com/itmo-escience/FusionCrowd/wiki/Tactic-Components) are called. If necessary, an agent routes are re-planned. Using an up-to-date road, tactic component sets preferred velocity.
- [Operational Components](https://github.com/itmo-escience/FusionCrowd/wiki/Operational-Components) are called. Using preferred velocity and information about neighbors and closest obstacles, it sets new agent velocity for the current step.
- [Navigation System](https://github.com/itmo-escience/FusionCrowd/wiki/Navigation-System) updates agent velocity, orientation and location of each agent. After that nearest neighbors are calculated for each agent to be used in the next step.