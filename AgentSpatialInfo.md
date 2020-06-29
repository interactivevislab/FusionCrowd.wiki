### Location: 
`<project_dir>/Navigation/AgentSpatialInfo.h`

### Description: 
Required part of the Agent definition. Stores agent spatial info, i.e. location, rotation, etc. Held by Navigation System.

### Stores:

| Name | Description |
| - | - |
| id | Unique agent id, used to refer to the agent. |
| radius | Radius of the agent's disk-shape. |
| maxSpeed | Navigation System will truncate agent speed to this value. |
| maxAccel | Navigation System will truncate agent speed change between steps to this value if `inertiaEnabled == true`. |
| prefSpeed | Comfortable speed for this agent. Always less than maxSpeed. May be used by Tactic Components when setting preferred velocity. |
| maxAngVelocity | Navigation System will truncate agent rotation rate between steps to this value if `inertiaEnabled == true`. |
| inertiaEnabled | Toggles truncating to maximum speed and rotation values. |
| type | Type of an agent: group or agent. Important for neighbors search . |
| collisionsLevel | Defines which kinds of interactions must be taken into account when searching neighbors. |
| prefVelocity | Velocity cone, which may be used to follow current route. More information here. |
| neighbourSearchShape | “Vision” area, where to search neighbors. |
| useNavMeshObstacles | Toggles usage of NavMesh obstacles, even if agent is not on the NavMesh. |