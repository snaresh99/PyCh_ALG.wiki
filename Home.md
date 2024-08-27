Welcome to the PyCh_ALG wiki!

1. Variable scope:
- Variable inside functions. Each time a function executes, a new local namespace is created. This represents a local environment that contains the names of the parameter and variables that are assigned by the function.
- To resolve a namespace when a function is called, the python interpreter first searches the local namespace (that is function itself) and if no match is found, it searches the global namespace. This global namespace is the module in which the function was defined. If the name is still not found, it searches the built-in namespaces. Finally, if this fails then the interpreter raises a NameError exception. 

a=10; b=20
def my_function():
global a
a=11; b=21
my_function()
print(a) #prints 11
print(b) #prints 20

![image](https://github.com/user-attachments/assets/25120954-6b25-489f-a771-4034d67747fe)
![image](https://github.com/user-attachments/assets/bed9dab3-c1a0-422c-87b1-41cc0f20b82b)

