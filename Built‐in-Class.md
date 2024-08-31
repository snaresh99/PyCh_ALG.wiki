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

By default, the string must use base 10. If conversion from a different base is desired, that base casn be indicated as a second, optional, parameter. For example, the expression int('7f', 16) evalutes to the integer 127).
int('7f', 16) evaluates to the integer 127.

Pg8 -T1
The float class:
* Float type is a typical literal form.
* Float class is the sole floating point type in python.
* For example, the literal 6.022e23 represents the mathematical value  6.022 * 10 ^23
* The constructor form of float() returns 0.0. When given a parameter, the constructor attempts to return the equivalent floating-point value.
 - Example: the call float(2) returns the floating-point value 2.0.
 - if the parameter to the constructor is a string, as with float ('3.14'), it attempts to parse that string as a floating point value, raising a value error as an exception.


Objects in python:
+++++++++++++++++++++
Sequence Types: The list, tuple, and str classes:
* The list, tuple and str are sequence types in python, representing a collection of values in which the order is significant.
* The list class is the most general, representing a sequence of arbitrary objects (akin to an array in other languages).
* The tuple class is an immutable version of the list class, benefiting from a stream lined internal representation.
* the str class is specifically designed for representing an immutable sequence of text characters. 

The list class:
* the list instance store sequence of objects.
* A list is a referential structure, as it is technically stores a sequence of references to its elements. 
* Elements of a list may be arbitrary objects (including the none object). Lists are array based sequences and are zero indexed, thus a list of length n has elements indexed from 0 to n-1 inclusive.
* Lists have valuable behaviors, including the ability to dynamically expand and contract their captacities as needed.
* [] is an empty list.
* ['red','green', 'blue'] is a list containing three string instances.
![image](https://github.com/user-attachments/assets/3eb29145-09bd-4163-bbd7-06f90e6183e5)


Tuple Class:
+++++++++++
* The tuple class provides an immutable version of a sequence, and therefore its instances have an internal representation that may be more streamlined than that of a list.
* Tuple has () to delimit a tuple.
* Important: To express a tuple of length one as a literal, a comma must be placed after the element, but within the parentheses. For example, (17,) is one element tuple. The reason for this requirements that, without the trailing comma, the expression (17) is viewed as a simple parenthesized numeric expression.

The Str Class:
++++++++++++++
Python str class is specifically designed to efficiently represent an immutable sequence of characters, based upon the unicode international character set. Strings have a more compact internal representation than the referential lists and tuples. 
* string literals can be enclosed in single quotes, as in 'hello', or double quotes, as in "hello".
* "Don't worry". Alternatively, the quote delimiter can be designated using a back slash has this purpose, the backslash must itself be escaped to occur as a natural character of the string literal, as in 'c:\\Python\\', for a string that would be displayed as C:\Python\.
* \n for new line
* \t for tab
* \u unicode character can be included, such as '20\u20AC'

python also supports delimiter ''' or """ to begin and end a string literal. The advantage of a such triple quoted strings is that new line characters can be embedded naturally. 



