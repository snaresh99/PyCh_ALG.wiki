All data types in Python are objects. In fact, pretty much everything is an object in Python,
including modules, classes, and functions, as well as literals such as strings and integers.
Each object in Python has a type, a value, and an identity. When we write greet =
"hello world" we are creating an instance of a string object with the value "hello
world" and the identity of greet. 

**The identity of an object acts as a pointer to the object's location in memory. The type of an object, also known as the object's class, describes the object's internal representation as well as the methods and operations it supports. Once an instance of an object is created, its identity and type cannot be changed.**

if a== b: #a and b have the same value
if a is b: # if a and b are the same object
if type(a) is type(b): # a and b are the same type
