Simply put: 

 Data Structure: is a systematic way of organizing and accessing data
 Algorithm: is a step by step procedure for performing some task in a finite amount of time.

The concepts are central to computing, but to be able to classify some data structures and algorithms as good we must have precise ways of analyzing them.

1. Characterize the running times of algorithms and data structure operations, with space usage also of being interest.
2. Running time is a natural measure of goodness, since time is a precious - Computer solutions should run as fast as possible. 
3. In general, the running time of an algorithm or data structure operation increases with the input size, although it may also vary for different inputs of the same size.
4. also, the running time is affected by the hardware environment (e.g, the processor, clock rate, memory, disk) and software environment (e.g., the operating system, programming language) in which the algorithm is implemented and executed.

All other factors being equal, the running time of the same algorithm on the same input data will be smaller if the computer has, say, a much faster processor or if the implementation is done in a program compiled into native machine code instead of an interpreted implementation. 

* If an algorithm has been implemented, we can study its running time by executing it on various test inputs and recording the time spent during each execution. A simple approach for doing this in python is by using the time function of the time module.
* This function reports the number of seconds, or fractions otherof, that have elapsed since a benchmark time known as the epoch. 


from time import time
stime = time()
run_alg
etime = time()
elapsed = etime -stime

* The time function measures relative to what is known as the wall clock. Because many processes share use of a computer's central processing unit or cpu, the elapsed time will depend on what other process are running on the computer when the test is performed.
* a fairer metric is the numbe rof cpu cycles that are used by the algorithm.

We can then visualize the results by plotting
the performance of each run of the algorithm as a point with x-coordinate equal to
the input size, n, and y-coordinate equal to the running time, t. Figure 3.1 displays
such hypothetical data.

![image](https://github.com/user-attachments/assets/30cb58e2-d8ca-4b43-b874-232b6d51e216)

![image](https://github.com/user-attachments/assets/04ba820c-311a-4cdc-a811-e4489d1ff7a9)

Challenges of Experimental Analysis:
++++++++++++++++++++++++++++++++++++
* Experimental studies of running times are valuable, especially when fine tuning production-quality code, there are three major limitations to their use for algorithm analysis:
1. Experimental running times of two algorithms are difficult to directly compare unless the experiments are performed on the same hardware and software environments.
2. Experiments can be done only on a limited set of test inputs; hence, they leave out the running times of inputs not included in the experiment.
3. An algorithm must be fully implemented in order to execute it to study its running time experimentally.

This last requirement is the most serious drawback to the use of experimental studies.
At early stages of design, when considering a choice of data structures or
algorithms, it would be foolish to spend a significant amount of time implementing
an approach that could easily be deemed inferior by a higher-level analysis.

Moving Beyond Experimental Analysis:
1. Our goal is to develop an approach to analyzing the efficiency of algorithms that:
a. allow us to evaluate the relative efficiency of any two algorithms in a way that is independent of the hardware and software environment.
b. Is performed by studying a high level description of the algorithm without need for implementation.
c. Takes into account all possible inputs.

Counting primitive operations:
+++++++++++++++++++++++++++++++
* To perform the running time of an algorithm without performing experiments, we perform an analysis directly on a high level description of the algorithm (either in the form of an actual code fragment, or language independent pseudo-code). We define a set of primitive operations such as the following:
a. assigning an identifier to an object.
b. Determining the object associated with an identifier.
c. performing an arithmetic operation 
d. comparing two numbers.
e. accessing a single element of a python list by index.
f. calling a function (excluding operations executed within the function).
g. returning from a function.

Formally, a primitive operation corresponds to a low-level instruction with an execution time that is constant. Ideally, this might be the type of basic operation that is executed by the hardware, although many of our primitive operations may be translated to a small number of instructions.

- Instead of trying to determine the specific execution time of each primitive operation, we will simply count how many primitive operations are executed, and use this number t as a measure of the running time of the algorithm.


Example:
+++++++
# first function ( Note the use of xrange)
def sum1(n):
'''
Take an input of n and return the sum of the numbers from 0 to n
'''
final_sum = 0
for x in range(n+1):
    final_sum += x
return final_sum

sum(10) = 55

# Second function
def sum2(n):
"""
 Take an input n and return from 0 to n
"""
return (n*(n+1))/2)
- First function iteratively adds the numbers, while the second function makes use of following:
![image](https://github.com/user-attachments/assets/0b6190bb-45cf-4614-8afd-4535872c23a9)

![image](https://github.com/user-attachments/assets/a8831907-4ada-45a9-9ad6-931c90d54e27)

 We can see that the second function is much more efficient! Running at much faster rate than the first. However, we can not use "time" to run as an objective measurement, because that will depend on the speed of the computer itself and hardware capabilities. So we will need to use another method. Big-O.

Very important to note:
++++++++++++++++++++++++
Formally, a primitive operation corresponds to a low-level instruction with an execution time that is constant. Ideally, this might be the type of basic operation that is executed by the hardware, although many of our primitive operations may be translated to a small number of instructions. Instead of trying to determine the specific execution time of each primitive operation, we will simply count how many primitive operations are executed, and use this number t as a measure of the running time algorithm.

* This operation count will correlate to an actual running time in a specific computer, for each primitive operation corresponds to a constant number of instructions, and there are only a fixed number of primitive operations. The implicit assumption in this approach is that the running times of different primitive operations will be fairly similar. Thus the number, t, of primitive operations an algorithm performs will be proportional to the actual running time o that algorithm.

Measuring Operations as a Function of input size:
+++++++++++++++++++++++++++++++++++++++++++++++++

* To capture the order of growth of an algorithm's running time, we will associated, with each algorithm, a function f(n) that characterizes the number of primitive operations that are performed as a function of the input size n. 

Focusing on the worst case input:
+++++++++++++++++++++++++++++++++++
An algorithm may run faster on some inputs that it does on others of the same size. Thus, we may wish to express the running time of an algorithm as the function of the input size obtained by taking the average over all possible inputs of the same size. Unfortunately, such an average case analysis is typically quite challenging. It requires us to define a probability distribution on the set of inputs, which is often a difficult task.

Very important: Average case analysis requires probability distribution on the set of inputs which is often a difficult task.
* Worst case analysis is much easier than average case analysis, as it requires only the ability to identify the worst case input, which is often simple. Also, this approach typically leads to better algorithms. 
* Making  the standard of success for an algorithm to perform well in the worst case necessarily requires that it will do well on every input.
* That is, designing of worst case leads to stronger algorithmic muscles, much like a track star who always practices running up an incline.

* That is, designing of worst case algorithms leads to stronger algorithmic muscles, much like a track star who always practicies by running up an incline.

The seven functions used in this book:
++++++++++++++++++++++++++++++++++++

#The constant function:
++++++++++++++++++++++
* The simplest function that we can think of is the constant function. This is the function, 
             f(n) = c

This is a function, for some fixed constant c, such as c = 5, c =27, or c = 2^10.

* That is, for any argument n, the constant function f(n) assigns the value c. In other words, it does not matter what the value of n is ; f(n) will always be equal to the constant value c.

* This is because we are most interested in integer functions, the most fundamental constant function is g(n) =1, and this is the typical constant function we use in the book.
* Note that any other constant function, f(n) = c, can be written as a constant c times g(n). That is f(n) = cg(n). in this case.

** As simple as it is , the constant function is useful in algorithm analysis, because it characterizes the number of steps needed to do a basic operation on a computer, like adding two numbers, assigning a value to some variable, or comparing two numbers.

#The logarithm function:
* ont of the interesting and sometimes even surprising aspects of the analysis of data structures and algorithms is the ubuquitous presence of the logarithm function, f(n)  = log to base b n for some constant b >1 This function is defined as follows:

![image](https://github.com/user-attachments/assets/3fcabcb4-791d-430b-b4f6-cf5fa797b558)

* The most common base for the logarithm function in computer science is 2, as computers store integers in binary, and because a common operation in many algorithms is to repeatedly divide an input in half. In fact, this base is so common that we will typically omit it form the notation when it is 2. That is, for us.

![image](https://github.com/user-attachments/assets/537c3763-402f-4309-a11c-6d24c5599433)

We note that most handled calculators have a button marked log, but this is typically for calculating the logarithm base 10 not base 2.

* Computing the logarithm function exactly for any integer n involve the use of calculus, but we can use an approximation that is good enough for our purposes without calculus. In particular, we can easily compute the smallest integer greater than or equal to lob to base b n its called ceiling, log to base b n.

![image](https://github.com/user-attachments/assets/eb5b3da4-fd6d-4884-8b00-bd6a108aacd5)

![image](https://github.com/user-attachments/assets/b8c885b0-87d3-4dd8-be9b-85f53e8fa16b)

#The Linear Function:
+++++++++++++++++++++

Another simple yet important function is the linear function:

           f(n) = n

that is, given an input value n, the linear function f assigns the value n itself. This function arises in algorithm analysis any time we have to do a single basic operation for each of n elements. 

For example, comparing a number x to each element of a sequence of size n will require n comparisons. The linear function also represents the best running time we can hope to achieve for any algorithm that process each of n objects that are not already in the computers memory, because reading in the n objects already requires n operations.


# The N-Log-N Function
++++++++++++++++++++++++++
The next function we discuss in this section is the n-log-n function, 
              f(n) = nlogn

That is, the function that assigns to an input n the value of n times the logarithm base-two of n. This function grows a little more rapidly than the linear function and a lot less rapidly than the quadratic function; therefore, we would greatly prefer an algorithm with a running that that is proportional to nlogn, than one with quadratic running time. We will see several important algorithms that exhibit a running time proportional to the n-log-n function. For example the fastest possible algorithms for sorting n arbitrary values require time proportional to nlogn.

# The quadratic function:
+++++++++++++++++++++++++++
Another function that appears often in algorithm analysis is the quadratic function.
        f(n) = n ^2
That is given an input value n, the function f assigns the product of n with itself ( in other words, " nsquared")

The main reason why the quadratic function appears in the analysis of algorithms is that there are many algorithms that have nested loops, where the inner loop performs a linear number of operations and the outer loop i s performed a linear number of times. Thus, in such cases, the algorithm performs n.n = n squared operations.

# The cubic functions and other polynomials
![image](https://github.com/user-attachments/assets/ddc8c32f-b8db-4d37-b9dd-f4909bd87021)

Another function used in the analysis of algorithms is the exponential function:
           f(n) = b to the power of n.
Where b is a positive constant, called the base, and the argument n is the exponent. That is, function f(n) assigns to the input argument n the value obtained by multiplying the base b by itself n times. As was the case with the logarithm function, the most common base for the exponential function in algorithm analysis is b =2.

for example, an integer word containing n bits can represent all the non-negative integer less than 2 to the power of n. if we have a loop that starts by performing one operation and then doubles the number of operations performed with each iteration, then the number of operations performed in the nth iteration is 2 to the power of n.

* We sometimes have other exponent besides n, however; hence, it is useful for us to know a few handy rules for working with exponents. In particular, the following exponent rules are quite helpful.


f(n) = 2 + 5n + n to the power of 2
f(n) = 1 + n to the power of 3
f(n) = 1
f(n) = n
f(n) = n to the power of 2.

We could argue that this book presents just four important functions used in algorithm analysis, but we will stick to saying that there are seven.

1. constant
2. Linear
3. Quadratic functions are too important to be lumped in with other polynomials.

Note: Running times that are polynomials with small degree are generally better than polynomial running times with larger degree.

# Summations:
* A notation that appears again and again in the analysis of data structures and algorithms is the summation, which is defined as follows:
![image](https://github.com/user-attachments/assets/4ace884a-de74-4d44-a0b6-c780dd432725)
# Comparing growth rates
* To sum up, tatble 3.1 shows, in order, each of the seven common functions used in algorithm analysis.
![image](https://github.com/user-attachments/assets/b32e25ec-481c-4ff9-bfeb-2113d677dd57)

# The ceiling and Floor functions

One additional comment concerning the functions above is in order. When discussing logarithms, we noted that the value is generally not an integer, yet the running time of an algorithm is usually expressed by means of an integer quantity, such as the number of operations performed. Thus, the analysis of an algorithm may sometimes involve the use of the floor function ceiling function, which are defined respectively as follows.

* [x] = the largest integer less than or equal to x.
* [x] = the smallest integer greater than or equal to x.

# Asymptotic Analysis
* In algorithm analysis, we focus on the growth rate of the running time as a function of the input size n, taking a "big-picture" approach. For example, it is often enough just to know that the running time of an algorithm grows proportionally to n.

** It is often enough just to know that the running time of an algorithm grows proportionally to n.

* We analyze algorithms using mathematical notation for functions that disregards constant factors.
* Namely, we characterize the running times of algorithms by using functions that map the size of the input, n, to values that corresponds to the main factor that determines the growth rate in terms of n. 
* The approach reflects that each basic step in pseudo-code description or a high level lauguage implementation may correspond to a small number of primitive operations.
* Thus, e can perform an analysis of an algorithm by estimating the number of primitive operations executed up to a constant factor, rather than getting bogged down in language specific or hardware specific analysis of the exact number of operations that execute on the computer.
* As a tangible example, we revist the goal of finding the largest element of a python list; we first used this example when introducing for loops on pg 21.

def find_max(data):
""" Return the maximum element from a nonempty python list"""
    biggest = data[0]
    for val in data:
        if val > biggest:
            biggest = val
    return biggest

Code fragment 3.1: a function that returns the maximum value of a python list.

* This is a classic example of an algorithm with a running time that grows proportional to n, as the loop executes once for each data element, with some fixed number of primitive operations executing for each pass. In the remainder of this section, we provide a framework to formalize this claim.

quick recap of integer numbers: Its a whole number that can be positive, negative or zero (not fractional).

Real numbers: Real numbers include any numbers positive and negative integers, fractional and irrational numbers, in other words any number that we can think of except complex numbers.

Remember from asymptotic analysis: In algorithms, we focus on the growth rate of the running time as a function of the input size n, taking a big-picture approach.
* We focus on the growth rate of the running time as a function of the input size n.
* We focus on the growth rate of the running time as a function of the input size n, taking a big picture approach. For example, it is often enough just to know that the running time of an algorithm grows proportionally to n.

# Big Oh or Big O Notation:
def sum1(n):
   """ Take an input of n and return the sum of the numbers from 0 to n
   """
   final_sum = 0
   for x in range(n + 1):
       final_sum += x
   return final_sum


def sum2(n):
   """
   Take an input of n and return the sum of the numbers from 0 to n
   """
   return (n*(n+1))/2

* Now we want to develop a notation to objectively compare the efficiency of these two algorithms.
* A good place to start would be to compare the number of assignments each algorithm makes.
* The original sum1 function will create an assignment n+1 times, we can see this from the range based function. This means it will assign the final_sum variable n+1 times. We can then say that for a problem of n size ( in this case just a number n) this function will take 1+n steps.
* This n notation allows us to compare solutions and algorithms relative to the size of the problem, since sum1(10) and sum1(10000) would take very different times to run but be using the same algorithm. We can also note that as n grows very large, the +1 wont have much effect. So let's begin discussing how to build a syntax for this notation.

Big-O notation describes how quickly runtime will grow relative to the input as input get arbitrarily large.

Let's examine some of these points more closely:
* Remember, we want to compare how quickly runtime will grows, not compare exact runtimes, since those can vary depending on hardware.
* Since we want to compare for a variety of input sizes, we are only concerned with runtime grow relative to the input. This is why we use n for the notation.
* As n gets arbitrarily large we only worry about terms that will grow the fastest as n gets large, to this point, Big-O analysis is also known as asymptotic analysis.

# The Big Oh notation from from DSA text book:
* Let f(n) and g(n) be functions mapping positive integers to positive real numbers. 
* We say that f(n) is O(g(n)), for n>=n0 if there is a real constant c>0 and an integer constant n0 >=1 such that
               f(n) <=cg(n), for n>=n0

* This definition is often referred to as the "big-oh" notation, for it is sometimes pronounced as "f(n_ is big-oh of g(n)."
![image](https://github.com/user-attachments/assets/2f6492f0-8287-4dcf-8915-e7fd4c72cc70)

Illustrating the big-Oh notation. The function f(n) is O(g(n)), since f(n)<=c.g(n) when n>=n0

Example 3.6: The function 8n + 5 is O(n)

Justification: By the big-Oh definition, we need to find a real constant c>0 and an integer constant n0>=1 such that 8n + 5 <= cn for every integer n>=n0.

* By the big-oh definition, we need to find a real constant c > 0 and an integer constant n0 >= 1 such that 8n + 5 <= cn for every integer n>= n0. 

* it is easy to see that a possible choice is c = 9 and n0 = 5. Indeed, this is one of infinitely many choices available because there is a trade-off between c and n0. For example, we could rely on constants c = 13 and n0 = 1.
* The big-oh notation allows us to say that a function f(n) is less than or equal to another function g(n) up to a constant factor and in the asymptotic sense as n grows toward infinity. This ability comes from the fact that the definition uses <= to compare f(n) to a g(n) times a constant, c, for the asymptotic cases when n>=n0. 
* However, it is considered poor taste to say"f(n) <=O(g(n))", since the big-oh already denotes the "less than or equal to" concept. Likewise, although common, it is not fully correct to say "f(n) = O(g(n))", with the usual understanding of the = relation. because there is no way to make sense of the symmetric statement, O(g(n)) = f(n)". It is best to say.
   f(n) is O(g(n))

* Alternatively, we can say "f(n) is order of g(n)". For the more mathematically inclined, it is also correct to say, "f(n) E O(g(n)). Even with this interpretation, there is considerable freedom in how we can use arithmetic operations with the big oh notation, and with this freedom comes a certain amount of responsibility.

* The big-Oh notation is used widely to characterize running times and space bounds in terms of some parameter n, which varies from problem to problem, but is always defined as a chosen measure of the "size" of the problem. For example, if we are interested in finding the largest element in a sequence, as with the find_max algorithm, we should let n denote the number of elements in that collection. 
* Using the big-Oh notation, we can write the following mathematically precise statement on the running time of algorithm find_max for any computer.
* The algorithm find_max, for computing the maximum element of a list of n numbers, runs in O(n) time.

* Justification: The initialization before the loop begins requires only a constant number of primitive operations. Each iteration of the loop also requires only a constant number of primitive operations, and the loop executes n times.


# UDEMY: DSA - Big O explanation:

# First function (Note the use of xrange since this is in Python 2)
def sum1(n):
    '''
    Take an input of n and return the sum of the numbers from 0 to n
    '''
    final_sum = 0
    for x in range(n+1): 
        final_sum += x
    
    return final_sum


def sum2(n):
    """
    Take an input of n and return the sum of the numbers from 0 to n
    """
    return (n*(n+1))/2

* Now we want to develop a notation to objectively compare the efficiency of these two algorithms, A good place to start would be to compare the number of assignments each algorithm makes.
- A good place to start with would be to compare the number of assignments each algorithm makes.
* The original sum1 function will create an assignment n+1 times, we can see this from the range based function.
* This means it will assign the final_sum variable n+1 times. We can then say that for a problem of n size (in this case just a number n) this function will take 1+n steps.
* This n notation allows us to compare solutions and algorithms relative to the size of the problem, since sum1(10) and sum1(100000) would take very different times to run but be using the same algorithm. 
* We can also note that as n grows very large, the +1 won't have much effect. 

Big-O notation describes how quickly runtime will grow relative to the input as the input gets arbitrarily large.

* As the input gets arbitrarily large.
- How quickly runtime will grow relative to the input as the input gets arbitrarily large.

![image](https://github.com/user-attachments/assets/43698cf9-cce1-4d24-b597-846262840b80)


 Remember, we want to compare how quickly runtime will grows, not compare exact runtimes, since those can vary depending on hardware.

* Since we want to compare for a variety of input sizes, we are only concerned with runtime grow *relative* to the input. This is why we use **n** for notation.

* As n gets arbitrarily large we only worry about terms that will grow the fastest as n gets large, to this point, Big-O analysis is also known as **asymptotic analysis**


As for syntax sum1() can be said to be **O(n)** since its runtime grows linearly with the input size. In the next lecture we will go over more specific examples of various O() types and examples. To conclude this lecture we will show the potential for vast difference in runtimes of Big-O functions.

## Runtimes of Common Big-O Functions

Here is a table of common Big-O functions:

from math import log
import numpy as np
import matplotlib.pyplot as plt
%matplotlib inline
plt.style.use('bmh')

# Set up runtime comparisons
n = np.linspace(1,10,1000)
labels = ['Constant','Logarithmic','Linear','Log Linear','Quadratic','Cubic','Exponential']
big_o = [np.ones(n.shape),np.log(n),n,n*np.log(n),n**2,n**3,2**n]

# Plot setup
plt.figure(figsize=(12,10))
plt.ylim(0,50)

for i in range(len(big_o)):
    plt.plot(n,big_o[i],label = labels[i])


plt.legend(loc=0)
plt.ylabel('Relative Runtime')
plt.xlabel('n')

![image](https://github.com/user-attachments/assets/fe77fe30-f7bf-4e60-9fb8-a53032c31d57)




















