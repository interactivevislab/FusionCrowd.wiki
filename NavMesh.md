Navigation mesh is a set of polygons – NavMeshNodes – which have mutual edges – NavMeshEdges and vertices. NavMeshLocalizer is responsible for location nodes on the NavMesh by point and building routes. 

QuadTree is an utility class, helping to resolve requests like “all nodes crossing this box” in O(log N).

![](https://raw.githubusercontent.com/itmo-escience/FusionCrowd/master/Documentation/NavMesh_1.png)

## NavMesh
### Location: 
`<project_dir>/Navigation/NavMesh/NavMesh.h`

### Description: 
Navigation mesh main class. Holds most of the data, nodes, edges, etc. Also responsible for loading navmesh from file.

### Important methods:

| Name | Description |
| - | - |
| GetNodeByID | Returns NavMeshNode by its unique id. |
| GetNodeByPos | Returns NavMeshNode by its position in an internal array. Yep, that’s dirty. Note: Useful when iterating over all NavMeshNodes. |
| GetEdge | Returns NavMeshEdge by its unique id. |
| GetObstacle | Returns NavMeshObstacle by its unique id. |
| GetVertices | Returns array of vertices of the NavMesh. **Note: NavMeshNodes hold vertex positions in this array, not vertices.** |
| Load | Loads NavMesh from specified path. |

## NavMeshNode
### Location: 
`<project_dir>/Navigation/NavMesh/NavNode.h`

### Description: 
Navmesh polygon representation.

### Important methods:
| Name | Description |
| - | - |
| getVertexCount | Returns count of the poly vertices. |
| getVertexID | Returns index of the vertex in the global vertex array, stored in NavMesh. |
| containsPoint | Returns true, if specified point is inside region. |
| getEdge | Returns edge mutual to this node by index. |
| getConnection | Returns edge mutual to this node and specified node. |
| GetBB | Return aligned bounding box of this node. |