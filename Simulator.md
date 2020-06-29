### Location: 
`<project_dir>/Simulator.h`

### Description: 
The main class of the library. Purpose: control a simulation state and an execution flow. Stores the most important components.

### Contains:
- Map of all agents (Agent)
  - Unique id
  - Current Goal
  - `weak_ptr`’s to operational, tactic and strategic models.
- All models: Operational components, Tactic Components, Strategy components 
- All Groups 
- Navigation System 
- Recording – data from previous simulation steps.

### Important methods:

| Name | Description |
| ------------- | ------------- |
| DoStep | Advance simulation for provided amount of seconds. One should consider using fraction of a second, preferably 0.1 or less. |
| AddAgent | Adds agent to the simulation, desired components and generates unique id. |
| RemoveAgent | Removes agent from the simulation and all components. |
| SetAgentGoal | Sets agent goal with certain geometry. |
| GetAgentsInfo | Returns spatial information (position, velocity, etc) on all agents enriched with component ids for all component levels. |