### Location: 
`<project_dir>/Groups/IGroup.h`

Group is a set of agents, moving in a certain formation. Soldiers, families, tourists are examples of such groups. Groups are important on tactic level, and act very much alike [Tactic Components](https://github.com/itmo-escience/FusionCrowd/wiki/Tactic-Components) for members of the group.

The most important properties of the group are:
- unique `id`
- shape
- members (blue)
- dummy agent (yellow)

Dummy agent is a “meta”-agent, acting like a simplified group representation. One of the [Tactic Components](https://github.com/itmo-escience/FusionCrowd/wiki/Tactic-Components) calculates path for the dummy agent normally. Dummy moves along the path while group members are trying to maintain certain relative positions.

![](https://raw.githubusercontent.com/itmo-escience/FusionCrowd/master/Documentation/Groups_1.png)

Another important thing is having groups introduces more complexity to neighbors search, as there are more interactions types than there were before:
- Agent – Agent
- Agent – Group
- Group – Group

### Important methods:

| Name | Description |
| - | - |
| AddAgent | Adds agent to the set of the group members. |
| GetRelativePos | Returns position of the group member relative to the dummy. |
| SetAgentPrefVelocity | Sets a preferred velocity of the group member to reach it’s relative position. |