### Purpose: 
Find route from current agent position to goal position and set [prefVelocity](https://github.com/itmo-escience/FusionCrowd/wiki/Agent#preferred-velocity).

### Location: 
`<project_dir>/TacticComponent/ITacticComponent.h`

### Important methods:

| Name | Description |
| - | - |
| Update | Set prefVelocity for each controlled agent for this time step. |
| GetId | Return unique component id |
| GetClosestAvailablePoint | Returns closest point in space, reachable using this component. For example, some points may not be reachable using NavMesh. |
| AddAgent | Adds agent to controlled set |
| DeleteAgent | Removes agent from controlled set |

## NavMesh Component
### Location: 
`<project_dir>/TacticComponent/NavMesh/NavMeshComponent.h`

### Description: 
Constructs agent routes on [NavMesh](https://github.com/itmo-escience/FusionCrowd/wiki/NavMesh). Uses funnel search algorithm to smooth path across mesh nodes ([Efficient Triangulation-Based Pathfinding](https://www.aaai.org/Papers/AAAI/2006/AAAI06-148.pdf)).

## NavGraph Component
### Location: 
`<project_dir>/TacticComponent/NavGraph/NavGraphComponent.h`

### Description: 
Constructs agent routes on [NavGraph](https://github.com/itmo-escience/FusionCrowd/wiki/NavGraph).


## External Control
### Location: 
`<project_dir>/TacticComponent/ExternalControl.h`

### Description: 
Used for controlling agent from external application, for example -- agent controlled with keyboard by player.