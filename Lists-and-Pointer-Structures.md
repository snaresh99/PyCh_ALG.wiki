#Lits Basics
* Python's list implementation is designed to be powerful and to encompass several different use cases.

Objective of this chapter:
* understand pointers in python.
* Treating the concept of nodes.
* Implementing singly, doubly, and circularly linked lists.

Of course, you don't carry your house around. What you would do is write the address of
the house down on a piece of scrap paper and hand it over to the agent. The house remains
where it is, but the note containing the directions to the house is passed around. You might
even write it down on several pieces of paper. Each one is small enough to fit in your
wallet, but they all point to the same house.

* As it turns out, things are not very different in python land. Those large image files remain in one single place in memory. What you do is create variables that hold the locations of those images in memory. These variables are small and can easily be passed around between different functions.

* The big benefit of pointers: They allow you to point to a potentially large segment of memory with just a simple memory address.
* Support for pointers exists in your computer's hardware, where it is known as indirect addressing.
* In python, you don't manipulate pointers directly, unlike in some other languages, such as C or Pascal. 

s = set()

 We would normally say that s is a variable of the type set. That is, s is a set. This is not strictly true, however. The variable s is rather a reference ( a "safe" pointer) to a set. The set constructor creates a set somewhere in memory and returns the memory location where that set starts.

Note: Python hides this complexity from us. We can safely assume that s is a set and that everything works fine.

Arrays:
++++++++
An array is a sequential list of data. Being sequential means that each element is stored right after the previous one in memory. If your array is really big and you are low on memory, it could be impossible to find large enough storage to fit your entire array. This will lead to problems.

ofcourse, the flip side of the coin is that arrays are very fast. Since each element follows from the previous one in memory, there is no need to jump around between different memory locations. This can be a very important point to take into considerations when choosing between a list and an array in your own real world applications.
![image](https://github.com/user-attachments/assets/02cda6a9-e69b-4766-bb5e-599d1a35bef8)


# Pointer Structures
* Contrary to arrays, pointer structures are lists of items that can be spread out in memory.
* This is because each item contains one or more links to other items in the structure. 
* What type of links these are dependent on the type of structure we have. 
* if we are dealing with linked lists, then we will have links to the next and possibly previous items in the structure. 
* In the case of a tree, we have a parent child links as well as sibling links. In a tile based game where the game map is built up of hexes, each node will have links to up to six adjacent map cells.

* There are several benefits with pointer structures, First of all, they don't require sequential storage space. Second, they can start small and grow arbitrarily as you add more nodes to the structure.

This comes at a cost. if you have a list of integers, each node is going to take up the same of an integer, as well as an additional integer for storing the pointer to the next node.

# Nodes:
* At the heart of lists ( and several other data structures) is the concept of a node. Before we go any further, let us consider this idea for a while:
>>> a = "Egg"
>>> b = "Beetroot"
>>> c = "carrot"

Now you have three variables, each with a unique name, a type, and a value. Wheat we do not have is a way of saying in which way the variables relate to each other. Nodes allows us to do this. A node is a container of data, together with one or more links to other nodes. A link is a pointer.

A simple type of node is one that only has a link to the next node.

![image](https://github.com/user-attachments/assets/fa348f2a-e98c-42f4-bce9-36362ef4f5e5)


# Finding Endpoints:
![image](https://github.com/user-attachments/assets/3e38a79f-3784-45db-8d53-82bf0c9dd71d)

#Node:

![image](https://github.com/user-attachments/assets/3d9ef4c2-c1c5-4e47-85f9-5c6017a0c414)

* you can add other things to the node class as you see fit. Just make sure that you keep in mind the distinction between node and data. if your node is going to create customer data then create a Customer class and put all the data there.
* one thing you may want to do is implement the __str__ method so that it calls the __str__ method of the contained object is called when the node object is passed as print.

def __str__(self):
    return str(data)
![image](https://github.com/user-attachments/assets/9c9f887a-4753-4339-9ad7-5a6eb35747af)

![image](https://github.com/user-attachments/assets/76b7a5f5-763b-46c6-812f-dc4ee1343005)


# Singly linked lists:
+++++++++++++++++++++++
* A singly linked list is a list with only one pointer between two successive nodes.
* It can only be traversed in a single direction, that is you can go from the first node in the list to the last node, but you cannot move from the last node to the first node.
*

>>> n1 = Node('eggs')
>>> n2 = Node('ham')
>>> n3 = Node('spam')
Next we link the nodes together so that they form a chain:
>>> n1.next = n2
>>> n2.next = n3

To traverse the list, you could do something like the following. We start by setting variable current to the first item in the list:

current = n1
while current:
   print(current.data)
   current = current.next

in the loop we print out the current element after which we set current to point to the next element in the list. We keep doing this until we have reached the end of the list.

There are, however, several problems with this simplistic list implementation.
* it requires too much manual work by the programmer.
* it is too error prone ( this is a consequence of the first point).
* too much of the inner workings of the list is exposed to the programmer.


Singly Linked List Class:
++++++++++++++++++++++++