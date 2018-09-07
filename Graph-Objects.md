# Graph
## General
The Graph can create for every comment in the comment forest of the json data a node whi
ch is possibly connected to it's child nodes.
The graph object is the base node of the graph and holds all the replies.

## Important Variables
**Submission submission**

holds all the replies of the submission from the model class.

# Node
## General
The node object holds the comment data as reference and it is possible to apply physics like forces.
It casts a line from itself to it's parent.

## Important Variables
The following variables should be manipulated by the user in the program or is useful in general.

**Comment comment**

_the node holds a comment Class object including all the data from the json data (as reference from the original loaded data from the model class)_

**List<GameObject> CommentNode**

_the node holds all replies of the comment as Gameobjects (as reference from the original loaded data from the model class)_

**List<GameObject> ParentCommentNode** 

_the node holds all the replies of the parent node as Gameobjects(neighbours) (as reference from the original loaded data from the model class)_

**float force**

_Force applied from the parent node to the current node_


**float force_neighbour**

_Force applied from the nearest neighbour to the current node_


**float force_sphere**

_Force applied from the origin of all nodes(the submission) to the current node_



**float max_velocity**

**float min_velocity**

**float velocity_magnitude**

_Current velocity of the node_


**float max_parent_distance**

**float min_parent_distance**

_Min/Max Distance from the parent node to the current node_

**float range_distance**

_tolerance value for the distance_



**float max_neighbour_distance**

**float min_neighbour_distance**

_Min/Max Distance from the nearest neighbour node to the current node_

**float neighbour_range_distance**

_tolerance value for the distance to the nearest neighbour_