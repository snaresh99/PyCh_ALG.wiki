Welcome to Trees: This is my long waiting favorite chapter. 

Yay! I completed this today.
# Basics Basics of Tree

* Tree Data Structures
* Implement Trees with Lists
* Implement Trees using OOP
* Implementing tree using priority queue.
* Interview questions.

ADT: Abstract Data Type:

Trees:
* Tree data structure has a root, branches, and leaves.
* The difference between a tree in nature and a tree in computer science is that a tree data structures has its root at the top and its leaves on the bottom.

![image](https://github.com/user-attachments/assets/938a0d9b-ae9c-4f0e-8e61-ca24bfa09992)

Property of Trees:
1. Trees have a hierarchy. More general things on top and specific things on bottom. No matter how deeply go into the classification tree, all the organisms are animals.
2. A second property of trees is that all of the children of one node are independent of children of another node.
3. A third property is that each leaf node is unique.

Example of Trees:
![image](https://github.com/user-attachments/assets/db27edc4-38ec-4828-abd6-b94b8b75fed1)

You have a small part of unix file system as a hierarchy. you can follow the path from root to subdirectory.
* You can move entire section of tree called sub trees to a different position of tree without affecting the lower levels of hierarchy.
* Entire sub tree starting with etc/ and you could re attach to user/
* Example: Webpage. Similar structure.

![image](https://github.com/user-attachments/assets/bd1ed7e3-bc84-41db-b9b0-72cf2c8ae96c)

# Common Vocabulary Terms with Trees:
* Node:
- A node is a fundamental part of a tree. It can have a name, which we call the key.
- A node may also have additional information. We call this additional information the "payload".
- While the payload information is not central to many tree algorithms, it is often critical in applications that make use of trees.

* Edge:
- Another fundamental part of a tree.
- An edge connects two nodes to show that there is a relationship between them.
- Every node (except the root) is connected by exactly one incoming edge from another node.
- Each node may have several outgoing edges.

Root:
 - The root of the tree is the only node in the tree that has no incoming edges.
![image](https://github.com/user-attachments/assets/aa86ce07-cf1e-43bf-bc91-6f89f71f8566)

Path:
- A path is an ordered list of nodes that are connected by edges.
- For example: Mammal -> Carnivora -> Felidae -> Felis  is a path there.

Children:
- The set of nodes "C" that have incoming edges from the same node to are said to be the children of that node.
![image](https://github.com/user-attachments/assets/6ddd235b-f01d-4ae4-8eb9-a47a6df4b962)

parent:
* A node is the parent of all the nodes it connects to with outgoing edges.
example child 1 is parent of node 1

![image](https://github.com/user-attachments/assets/d83e514c-0389-47b6-8b1e-0dd11e193600)

Siblings
- Nodes in the tree that are children of the same parent are said to be siblings.
![image](https://github.com/user-attachments/assets/9bdc9191-1224-4f96-acff-cdc541e79ab8)

Sub Tree: 
* A subtree is a set of nodes and edges comprised of a parent and all the descendants of  that parent.
![image](https://github.com/user-attachments/assets/8cb95ecd-536c-4045-a850-018ea7a4da41)

Leaf node:
* A leaf node is a node that has no children.
![image](https://github.com/user-attachments/assets/6776210e-0249-4bc5-847f-b980b469f558)

Levels:
* The level of a node "n" is the number of edges on the path from the root node to n.
![image](https://github.com/user-attachments/assets/4d38a318-cfbe-42d2-aa75-5ebb5d76b597)

Example: Node 1 and Node 2 takes exactly 1 path to get back to root node.
Example 2: Node 3, 4, 5, and 6 takes exactly 2 path to get back to root node.








