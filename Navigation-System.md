Manages spatial data for agents. Performs position updates, neighbors searches, obstacle searches. 

Most components can be found at `<project_folder>/Navigation/`


## Update
At each simulation step, [Simulator](https://github.com/itmo-escience/FusionCrowd/wiki/Simulator) calls the `Update(timeStep)` method. Navigation System updates current position, velocity and orientation of each agent and calculates neighbors for all agents afterwards.


## AgentSpatialInfo

## Neighbours search
Search is being performed once on each simulation step, and performed after altering positions of all agents. Current search implementation is CPU-only. Each agent holds shape of the “vision” area at `AgentSpatialInfo.neighbourSearchShape` which implements `Math/Shapes/Geometry2D`. Search algorithm is implemented in class `NeighborsSeeker`.


### Search algorithm
Split to grid, then in parallel