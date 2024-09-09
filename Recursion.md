* One way to describe repetition within a computer program is the use of loops, such as Python's while loop and for-loop constructs described in section 1.4.2. 
- an entirely different way to achieve repetition is through a process known as recursion.
- Recursion is a technique by which a function makes one or more calls to itself during execution, or by which a data structure relies upon smaller instances of the very same type of structure in its representation.
- There are may examples of recursion in art and nature. For example, fractal patterns are naturally recursive. 
- In computing, recursion provides an elegant and powerful alternative for performing repetitive tasks. In fact, a few programming languages such as scheme, smalltalk) do not explicitly support looping constructs and instead rely directly on recursion to express repetition. 
* Most modern programming languages support functional recursion using the identical mechanism that is used to support traditional forms of functional calls.
* When one invocation of the function makes a recursive call, that invocation is suspended until the recursive call completes.

# Recursion is important:
* Recursion is an important technique in the study of data structures and algorithms.

a. The factorial function ( commonly denoted as n!) is a classic mathematical function that has a natural recursive definition.
b. An English ruler has a recursive pattern that is simple example of a fractal structure.
c. Binary search: is among the most important computer algorithms. It allows us to efficiently locate a desired value in a data set with upwards of billions of entries.
- It allows us to efficiently locate a desired value in a data set with upwards of billions of entries.
d. The file system for a computer has a recursive structure in which directories can be nested arbitrarily deeply within other directories.
- Recursive algorithms are widely used to explore and manage these file systems.

def factorial(n):
    if n == 0:
        return 1
    else:
        print("Factorial in recursive way with n value as ", n)
        return n*factorial(n-1)
    
if __name__ == "__main__":
    fact = factorial(5)
    print("Factorial in recursion way is ", fact)

This function does not use any explicit loops. Repetition is provided by the repeated recursive invocations of the function.
* This function does not use any explicit loops. Repetition is provided by the repeated recursive invocations of the function.
there is no circularity in the definition, because each time the function is invoked, its argument is smaller by one, and when a base case is reached, no further recursive calls are made.

* We illustrate the execution of a recursive function using a recursion trace. Each entry of the trace corresponds to a recursive call. Each new recursive function call is indicated by a downward arrow to a new invocation. 
![image](https://github.com/user-attachments/assets/14888dcf-bec7-4e09-b8d2-32e4ce6519ed)

* A recursion trace closely mirrors the programming language's execution of the recursion. In python, each time a function (recursive or otherwise) is called, a structure known as an activation record or frame is created to store information about the progress of that invocation of the function. This activation record includes a namespace for storing function calls parameters and local variables and information about which command in the body of the function is currently executing.

* A recursion trace closely mirrors the programming language's execution of the recursion.
- In Python, each time a function(recursive or otherwise) is called, a structure known as an activation record or frame is called is created to store information about the progress of that invocation of the function.
- this activation record includes a namespace for storing the function call's parameters and local variables and information about which command in the body of the function is currently executing.
- When the execution of a function leads to a nested function call, the execution of the former call is suspended and its activation record stores the place in the source code at which the flow of the control should continue upon return of the nested call.
- This process is used both in the standard case of one function calling a different function, or in the recursive case in which function invokes itself.
- The key point is that there is a different activation record for each active call.


# Drawing an English Ruler
* In the case of computing a factorial, there is no compelling reason for preferring recursion over a direct iteration with a loop. As a more complex example of the use of recursion, consider how to draw the markings of atypical English ruler.
- As a more complex example of the use of recursion, consider how to draw the markings of a typical English ruler.
 * For each inch, we place a tick with a numeric label. 
 * We denote the length of the tick designating a whole inch as the major tick length.

In general, an interval with a central tick length L>=1 is composed of:
* an interval with a central tick length L -1
* A single tick of length L.
* An interval with a central tick length L-1





