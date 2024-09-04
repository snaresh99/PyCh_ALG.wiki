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

