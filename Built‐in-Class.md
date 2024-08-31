Difference between mutable and immutable?

Mutable data types are those whose values can be changed. Immutable data types are those whose values cannot be changed.

Mutable data types are those whose values can be changed. Immutable data types are those whose values cannot be changed.

Bool -> Boolean value -> Yes its immutable.
int -> Integer -> Immutable
float -> floating point number -> immutable
list -> mutable sequence of objects -> immutable.
tuple -> immutable sequence of objects -> immutable.
str -> Character string -> immutable.
set -> Un ordered set of distinct objects -> mutable.
frozenset -> immutable form of set class.
dict -> associative mapping -> mutable

Bool => the default constructor, bool() returns False.
* python allows the creation of a boolean value from a non boolean type using the syntax bool (foo) for value foo. The interpretation depends upon the type of the parameter. 
* Number evaluate to false if zero, and true if non-zero..
* sequences and other containers types, such as strings and lists evaluate to False if empty and True if nonempty. An important application of this interpretations is the use of non boolean values as a condition in a control structure.

The int class:
++++++++++++++
* The int and float classes are the primary numeric types in Python. 
* The int class is designed to represent integer values with arbitrary magnitude.
* unlike java and c++, which support different integral types with different precisions e.g., int, short, long Python automatically chooses  the internal representation for an integer based upon the magnitude of its value.
* typical literals for integers include 0, 137 and -23. In some contexts, it is convenient to express an integral value using binary, octal or hexadecimal. That can be done by using aprefix of the number 0 and then a character to describe the base.
-> 0b1011, 0o52 (octal representation) and 0x7f.

=> The integer constructor, int(), returns value 0 by default. But this constructor can be used to construct an integer value based upon an existing value of another type.

if f represents floating point value, the syntax int(f) produces the truncated value of f. 

Examples: int(3.99) produce value 3, while int(-3.9) produces value -3.

By default, the string must use base 10. If conversion from a different base is desired, that base casn be inticated as a second, optional, parameter. For example, the expression int('7f', 16) evalutes to the integer 127).
int('7f', 16) evaluates to the integer 127.




