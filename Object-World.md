# Instatiation:
* the process of creating a new instance of a class is known as instantiation.
* in general, the syntax for instantiating an object is to invoke the constructor of a class.
* for example: if there were a class named widget, we could create an instance of that class using a syntax such as w = Widget(),  assuming the constructor does not require any parameters.
* If the constructor does require parameters, we might use  a syntax such as Widget(a,b,c) to construct new instance.
* Many of python's built in classes support what is knwon as a literal form for designating new instances. For example, the command temperature = 98.6 results in the creation of new instance of the float class; the term 98.6 in that expression is a literal form.
* From programmers prespective, yet another way to indirectly create a new instance of a class is to call a function that creates and returns such an instance.
* For example, python has  built in function named sorted that takes a sequence of comparable elements as a parameter and returns a new instance of the list class containing those elements in sorted order.

Calling Methods:
++++++++++++++++
* Traditional functions that are invoked with syntax such as sorted(data).
* Data is a parameter sent to the function.
* Python classes may also define one or more methods ( also known as member functions), which are invoked on a specific instances of a class using the dot operator.
* Python's list class has a method named sort that can be invoked on a specific instance of a class using the dot operator.
* data.sort(): This particular method rearranges the contents of the list so that they are sorted.
* The expression to the left of the dot identifies the object upon which the method is invoked. Often, this will be an identifier (e.g., data)., but we can use dot operator to invoke a method upon the immediate result of some other operation.
* if response identified is a string instance, the syntax response.lower().startswith('y') first evaluates the metod call, response.lower(), which itself returns a new string instance, and then the startswith('y) modthod is called on that intermediate string.

* When using a method of a class, it is important to understand its behavior. Some methods return information about the state of an object, but do not change that state. These are known as accessors.
* Some methods return information about the state of an object, but do not change that state. These are known as accessors.




Creating and using objects:
* w = Widget()
* Widget(a, b, c) to construct a new instance.
temperature = 98.6 results in the creation of a new instance of the float class; the
term 98.6 in that expression is a literal form.

Python’s list class has a method named sort that can be
invoked with a syntax such as data.sort( ).

The expression to the left of the dot identifies the object upon which the method
is invoked.
