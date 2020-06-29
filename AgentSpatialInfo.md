### Location: 
`<project_dir>/Navigation/AgentSpatialInfo.h`

### Description: 
Required part of the [Agent](https://github.com/itmo-escience/FusionCrowd/wiki/Agent) definition. Stores agent spatial info, i.e. location, rotation, etc. Held by [Navigation System](https://github.com/itmo-escience/FusionCrowd/wiki/Navigation-System).

### Stores:

| Name | Description |
| - | - |
| id | Unique agent id, used to refer to the agent. |
| radius | Radius of the agent's disk-shape. |
| maxSpeed | [Navigation System](https://github.com/itmo-escience/FusionCrowd/wiki/Navigation-System) will truncate agent speed to this value. |
| maxAccel | [Navigation System](https://github.com/itmo-escience/FusionCrowd/wiki/Navigation-System) will truncate agent speed change between steps to this value if `inertiaEnabled == true`. |
| prefSpeed | Comfortable speed for this agent. Always less than maxSpeed. May be used by [Tactic Components](https://github.com/itmo-escience/FusionCrowd/wiki/Tactic-Components) when setting preferred velocity. |
| maxAngVelocity | [Navigation System](https://github.com/itmo-escience/FusionCrowd/wiki/Navigation-System) will truncate agent rotation rate between steps to this value if `inertiaEnabled == true`. |
| inertiaEnabled | Toggles truncating to maximum speed and rotation values. |
| type | Type of an agent: group or agent. Important for [neighbors search](https://github.com/itmo-escience/FusionCrowd/wiki/Navigation-System#neighbours-search) . |
| collisionsLevel | Defines which kinds of interactions must be taken into account when [searching neighbors](https://github.com/itmo-escience/FusionCrowd/wiki/Navigation-System#neighbours-search). |
| prefVelocity | Velocity cone, which may be used to follow current route. More information [here](https://github.com/itmo-escience/FusionCrowd/wiki/Agent#preferred-velocity). |
| neighbourSearchShape | “Vision” area, where to [search neighbors](https://github.com/itmo-escience/FusionCrowd/wiki/Navigation-System#neighbours-search). |
| useNavMeshObstacles | Toggles usage of NavMesh obstacles, even if agent is not on the NavMesh. |