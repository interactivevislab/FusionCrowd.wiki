Navigation graph is a set of edges - NavGraphEdge - which have mutual nodes - NavGraphNode.

## NavGraph
### Location: 
`<project_dir>/Navigation/NavGraph/NavGraph.h`

### Description: 
Navigation graph main class. Holds data of nodes and edges. Also responsible for loading navgraph from file.

### Important methods:

| Name | Description |
| - | - |
| GetNode| Returns NavGraphNode by its unique id. |
| GetClosestNodeIdByPosition | Returns id of a closest to spesified position NavGraphNode from a specified array of nodes. |
| GetClosiestPointAndNodeId | Returns position and id of a closest to spesified position NavGraphNode from an internal array of nodes. |
| GetOutEdges | Returns an array of NavGraphEdges that point away from the node specified by id. |
| GetInEdges | Returns an array of NavGraphEdges that point towards the node specified by id. |
| GetOutNeighbours | Returns an array of NavGraphNodes that can be reached from current node. |
| GetInNeighbours| Returns an array of NavGraphNodes from which current node can be reached. |
| GetAllNodes | Returns an array of all NavGraphNodes in NavGraph. |