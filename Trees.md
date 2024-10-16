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

Height:
- The height of a tree is equal to the maximum level of any node in the tree.
![image](https://github.com/user-attachments/assets/3a0b4d81-a33e-4d24-b905-fac9a3a32598)

Full Definition of a Tree:
++++++++++++++++++++++++++
A Tree consists of a set of nodes and a set of edges that connect pairs of nodes. A tree has the following properties.

a. One node of the tree is designated as the root node.
b. Every node n, except the root node, is connected by an edge from exactly one other node p, where p is the parent of n.
c. A unique path traverses from the root to each node.
d. If each node in the tree has a maximum of two children, we say that the tree is a binary tree.

![image](https://github.com/user-attachments/assets/5bef9730-a00e-4ce2-9f94-068fd3796bf6)
# Recursive Definition of a Tree:
- A tree is either empty or consists of a root and zero or ore subtrees, each of which is also a tree.
- The root of each subtree is connected to the root of the parent tree by an edge.

![image](https://github.com/user-attachments/assets/8986c6a1-8f53-4413-8dde-a5f43d76a504)

A tree is either empty or consists of a root and zero or sub trees.

Recursive explanation: Recursion section, recursion can be used to define trees and define tree reversal algorithms.

Each of three subtrees also have roots there could be at least 4 nodes.

# Tree representation implementation
List of lists
- In a list of list tree, we will store the value of the root node as the first element of the list.
- The second element of the list will itself be a list that represents the left subtree.
- the third element of the list will be another list that represents the right subtree.

![image](https://github.com/user-attachments/assets/c03f73ba-d3bd-4b7e-b6ce-1c41b5e35eea)

# Tree Traversal:
* Tree traversal
* Preorder
* inorder
* post order

Tree Traversal
+++++++++++++
* There are three commonly used patterns to visit all the nodes in a tree.
* The difference between these patterns is the order in which each node is visited (a traversal)
* The three traversals we will look at are preorder, in order, post order.

# Pre Order Traversal
* In Pre order traversal, we visit the root node first, then recursively do a pre order traversal of the left subtree, followed by a recursive pre order traversal of the right sub tree.
* In an in order traversal, we recursively do an inorder traversal on the left subtree, visit the root node, and finally do a recursive inorder traversal of the right sub tree.
* In  a post order traversal, we recursively do a post order traversal of the left subtree and the right sub tree followed by a visit to the root node.

Pre-Order Recursive Implementation:
==================================
* Base case is simply to check if the tree exists.
* if the tree parameter is None, then the function returns without taking any action.

def preorder(tree):
    if tree:
        print(tree.getRootVal())
        print(tree.getLeftChild())
        print(tree.getRightChild())

Pre-order implementation:
+++++++++++++++++++++++

def preorder(self):
    print(self.key)
    if self.leftChild():
        self.leftChild.preorder()
    if self.rightChild():
        self.rightChild.preorder()


Pre-Order Best Implementation:
+++++++++++++++++++++++++++++++
* Implementing preorder as an external function is probably better in this case.
* The reason is that you very rearely want to just traverse the tree.
in most cases you are going to want to accomplish something else while using one of the basic traversal patterns.
* we will write the rest of the traversals as external functions.

Post Order Traversal:
++++++++++++++++++++
The algorithm for the post order traversal is nearly identical to preorder except that we move the call to print to the end of the function.

def postorder(tree):
    if tree! = None:
        postorder(tree.getLeftChild())
        postorder(tree.getRightChild())
        print(tree.getRootVal())

In Order Traversal:
++++++++++++++++++
* In the inorder traversal we visit the left subtree, followed by the root, and finally the right subtree,
* Notice that in all three of the traversal functions we are simply changing the position of the print statement with respect to the two recursive function calls.

def inorder(tree):
    if tree != None:
        inorder(tree.getLeftChild())
        print(tree.getRootVal())
        inorder(tree.getRightChild())

# Priority Queues with Binary Heaps:
What is a priority queue?
* One important variation of a queue is called a priority queue.
* A priority queue acts like a queue in that you dequeue an item by removing it form the front.
* However, in a priority queue the logical order of items inside a queue is determined by their priority.
* The highest priority items are at the front of the queue and the lowest priority items are at the back.
* When you enqueue an item on a priority queue, the new item may move all the way to the front depending on its priority.
* The classic way to implement a priority queue is using a data structure called binary heap.
* A binary heap will allow us to both enqueue and dequeue items in O(logn).
* The binary heap has two common variations: The min heap, in which the smallest key is always at the front, and the max heap, in which the largest key is always at the front.

# Binary Heap Operations:
++++++++++++++++++++++++++
The basic operations we will implement for our binary heap are as follows:
* BinaryHeap(): Creates a new, empty, binary heap.
* insert(k) adds a new item to the heap.
* findMin() returns the item with the minimum key value, leaving item in the heap.
* delMin() returns the item with the minimum key value, removing the item from the heap.
* isEmpty() returns true if the heap is empty, false otherwise.
* size() returns the number of items in the heap.
* buildHeap(list) builds a new heap from a list of keys.

* in order to make our heap work efficiently, we will take advantage of the logarithmic nature of the binary tree to represent our heap.
* in order to guarantee logarithmic performance we must keep our tree balanced.
* A balanced binary tree has roughly the same number of nodes in the left and right subtrees of the root.
* in our heap implementation we keep the tree balanced by creating a complete binary tree.
* A complete binary tree is a tree in which each level has all of its nodes.

![image](https://github.com/user-attachments/assets/2355d79e-f0b9-4dbe-abb2-a4c4cfeb2fef)

![image](https://github.com/user-attachments/assets/4e2e0881-9cb2-4d70-aaae-20d9fcf289c2)

Binary Heaps Implementation:
* Start off with our list representation code.
Class BinHeap:
    def __init__(self):
        self.heapList = [0] # Initilize the current list
        self.currentSize = 0 # Really just for simplyfy and call the other methods later on.

* The next method we will implement is insert. The easiest, and most efficient , way to add an intem to a list is to simply append the item to the end of the list.
* The next method we will implement is insert. The easiest, and most efficient, way to add an item to a list is to simply append the item to the end of the list.
- The good news about appending is that it guarantees that we will maintain the complete tree property.
- The bad news about appending is that we will very likely violate the heap structure property.
- However, it is possible to write a method that will allow us to regain the heap structure property by comparing the newly added item with its parent.
- if the newly added item is less than its parent, then we can swap the item with its parent.
- let's see the series of swaps needed to percolate the newly added item up to its proper position in the tree!

Swap1:

![image](https://github.com/user-attachments/assets/362c0e51-e737-48d8-b09a-c95a1b01a3f6)

![image](https://github.com/user-attachments/assets/599f6cb8-e1fe-43ef-a8ec-122259f30c10)

Swap2:
![image](https://github.com/user-attachments/assets/3e00c460-318c-4a57-bc54-21e94646be9b)

* Notice that when we percolate an item up, we are restoring the heap property between the newly added item and the parent.
* we are also preserving the heap property for any siblings.
* of course, if the newly added item is very small, we may still need to swap it up another level.
* in fact, we may need to keep swapping until we get to the top of the tree.

https://en.wikipedia.org/wiki/Heap_(data_structure)

# Heap
* In computer science, a heap is a tree-based data structure that satisfies the heap property:
* In a max heap, for any given node C, if P is a parent node of C, then the key( the value) of P is greater than or equal to the key of C. In a min heap, the key of P is less than or equal to the key of C. The node at the top of the heap (with no parents) is called the root node.

* The heap is one maximally efficient implementation of an abstract data type called a priority queue, and in fact, priority queues are often referred to as heaps, regardless of how they may be implemented. 
* In a heap, the highest (or lowest) priority element is always stored at the root. However, a heap is not a sorted structure; it can be regarded as being partially ordered.
* A heap is a useful data structure when it is necessary to remove the object with the highest (or lowest) priority, or when insertions need to be interspersed with removals of the root node.

* Binary heap: A binary heap is a heap data structure that takes the form of a binary tree. Binary heaps are common way of implementing priority queues. 
- A binary heap is defined as a binary tree with two additional constraints:
a. shape property: A binary heap is a complete binary tree; that is, all levels of the tree, except possibly the last one (deepest) are fully filled, and, if the last level of the tree is not complete, the nodes of that level are filled from left to right.
b. Heap property: the key stored in each node is either greater than or equal to >= or less than or equal to (<=) the keys in the node's children, according to some total order.
![image](https://github.com/user-attachments/assets/6da1484f-5019-43b1-84d6-0bb7fa65e6c6)

* Heaps where the parent key is greater than or equal to the child keys are called max heaps. Those where it is less than or equal to are called min heaps. 
* Efficient (that is, logarithmic time) algorithms are known for the two operations needed to implement a priority queue  on a binary heap:
a. inserting an element.
b. Removing the smallest or largest element from (respectively) a min heap or max heap.

Binary heaps are also commonly employed in the heapsort sorting algorithm, which is an in place algorithm because binary heaps can be implemented as a implicit data structure, sorting keys in an array and using their relative positions within that array to represent child parent relationships.

https://en.wikipedia.org/wiki/Binary_heap

Heap operations:
- Both insert and remove operations modify the heap to preserve the shape property first, by adding or removing from the end of the heap. Then the heap property is restored by traversing up or down the heap.
- Both operations take O(logn) time.

Insert:
* To insert an element to a heap, we perform the following steps:
1. Add the element to the bottom level of the heap at the left most open space.
2. Compare the added element with its parent; if they are in the correct order , stop.
3. if not, swap the element with its parent and return to the previous step.

step 2 and 3, which restore the heap property by comparing and possibly swapping a node with its parent, are called the up heap operation( also known as bubble-up, percolate up, shift -up, trickel up, ).




































