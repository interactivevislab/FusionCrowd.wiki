### Purpose: 
Calculates final velocity based on neighbors, obstacles and `prefVelocity`.

### Location: 
`<project_dir>/OperationComponent/IOperationComponent.h`

### Important methods:

| Name | Description |
| - | - |
| Update | Set prefVelocity for each controlled agent for this time step. |
| GetId | Return unique component id |
| AddAgent | Adds agent to controlled set |
| DeleteAgent | Removes agent from controlled set |

## Available Components and Their Location
There are several components that are available for simulation:
- Karamouzas - `<project_dir>/OperationComponent/KaramouzasComponent.h`
- Helbing - `<project_dir>/OperationComponent/HelbingComponent.h`
- ORCA - `<project_dir>/OperationComponent/ORCAComponent.h`
- Zanlungo - `<project_dir>/OperationComponent/ZanlungoComponent.h`
- PedVO - `<project_dir>/OperationComponent/PedVOComponent.h`
- Switching - `<project_dir>/OperationComponent/SwitchingComponent.h`
- Bicycle - `<project_dir>/OperationComponent/bicycleComponent.h`
- GCF - `<project_dir>/OperationComponent/GCFComponent.h`
- Strict- `<project_dir>/OperationComponent/StrictComponent.h`