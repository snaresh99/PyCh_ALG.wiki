Python’s syntax relies heavily on the use of whitespace. Individual statements
are typically concluded with a newline character, although a command can extend
to another line, either with a concluding backslash character (\), or if an opening
delimiter has not yet been closed, such as the { character in defining value map.

Identifiers, Objects, and the Assignment Statement:
temperature = 98.6
- This command establishes temperature as an identifier also knowns as a name and then associates it with the object expressed on the right hand side of the equal sign, in this case a floating point object with value 98.6. We portray the outcome of this assignment in the following figure.

![image](https://github.com/user-attachments/assets/36f51ee0-84f2-4c3c-b532-8ebf72488a90)

The identifier references an instance of the float class having value 98.6.

Note: The primary restriction of an identifier cannot begin with a numeral.

Pg5:
* The semantics of a python identifier is most similar to a reference variable in Java or a pointer variable in c++
* Each identifier is implicitly associated with a memory address of the object to which it refers.
* A python identifier may be assigned to a special object named None, serving a similar purpose to a null reference in Java or C++.
* Unlike java and C++, python is a dynamically typed language, as there is no advance declaration associating an identifier with a particular data type.
* An identifier can be associated with any type of object, and it can later be reassigned to another object of the same (or different) type. Although an identifier has no declared type, the object to which it refers has a definite type. 
- In our first example, the characters 98.6 are recognized as a floating point literal, and thus the identifier temperature is associated with an instance of the float class having that value.
-  A programmer can establish an alias by assigning a second identifier to an existing object. Continuing with our earlier example.

![image](https://github.com/user-attachments/assets/9033063a-ae1e-4305-9946-928bb740063b)

temperature = temperature + 5.0

![image](https://github.com/user-attachments/assets/f6528b69-f35c-4a1f-b7d9-c69df1d951a4)
The execution of this command begins with the evaluation of the expression on the right-hand side of the = operator. That expression, temperature + 4.0, is evaluated basedon the existing binding of the name temperature, and so the result has value 102.6, that is 98.6 +4.0. That result is stored as a new floating point instance, and only then is the name on the left hand side of the assignment statement, temperature, re assigned to the result. 

The temperature identifier has been assigned to a new value, while original continues to refer to the previously existing value.

Creating and using objects:
+++++++++++++++++++++++++++
- the process of creating a new instance of a class is known as instantiation.
- In general, the syntax for instantiating an object is to invoke the constructor of a class. 
- for instance if there were a class named model, we could create an instance of that class using a syntax such as m = model, assuming that the constructor does not require any parameters.
- if the constructor does require parameter, we might use a syntax such as Model(p, q, r) to construct a new instance.
- for example the command temperature  = 69.9 results in the creation of a new instance of the float class; the term 69.9 in that expression is a literal form. 
- Another way to indirectly create a new instance of a class is to call a function that creates and returns such an instance.
- for example, python has a built in function named sorted that takes sequence of comparable elements as a parameter and returns a new instance of the list class containing those elements in a sorted order.

- from a programmers perspective, yet another way to indirectly create a new instance of a class is to call a function that creates and returns such an instance.
- for example, python has a built in function named sorted that takes a sequence of comparable elements as a parameter and returns a new instance of the list class containing those elements in sorted order.

Calling Methods:
++++++++++++++++
- sorted(data). In this case data is a parameter sent to the function.
- Python classes may also define one or more methods (also knwons as member functions) which are invoked on a specific instance of a class using the dot(. ) operator.
- python list class has a method named sort that can be invoked with a syntax such as data.sort().
- this particular method rearranges the contents of the list so that they are sorted.
the expression to the left of the dot identifies the object upon which the method is invoked. Often, this will be an identifier (e.g., data), 

- Python's list class has a method named sort that can be invoked with a syntax such as a data. sort().

=> The expression data.sort() to the left of the dot identifies the object upon which the method is invoked. Often, this will be an identifier e.g., data, but we can use the dot operator to invoke a method upon the immediate result of some other operation.

=> response.lower().startswith('y')
first evaluates the method call, response.lower(), which itself returns a new string instance, and then the startswith('y') method is called on that intermediate string.

=> Very important: When using a method of a class, it is important to understand its behavior. Some methods return information about the state of an object, gut do not change that state. These are known as accessors. Other methods, such as the sort method of the list class, do change the state of an object. These methods are known as mutators or update methods.

Accessors: some methods return informaiton about the state of an object, but do not change that state.

Mutators or update methods: other methods, such as the sort method of the list class, do  change the state of an object. These methods are known as mutators or update methods.






