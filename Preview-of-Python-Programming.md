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

![image](https://github.com/user-attachments/assets/f6528b69-f35c-4a1f-b7d9-c69df1d951a4)


