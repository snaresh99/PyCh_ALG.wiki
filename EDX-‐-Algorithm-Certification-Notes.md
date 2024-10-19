# Merge Sort Pseudo Code:
1. Two recursive calls: Recursively sort 1st half of input array
* recursively sort second half of input array
* merge two sorted sublists into one

Note: ignoring if array has odd elements.
* recursively sort. 

Merge sort pseudo code:
c = output array [ length = n ]
A = 1st sorted array [n/2]
B = 2nd sorted array [n/2]

i = 1
j = 1

Merging two arrays
for k =1 to n
 if  A(i) < B(j)
    C(k) = A(i)
    i++
 else: [B(j) < A(i)]
    c(k) = B(j)
    j++

end
![image](https://github.com/user-attachments/assets/ff322e72-a6b4-4292-9d4e-db15348018a0)

Merge Sort Running Time? What is the running time of merge sort algorithm:
* Running time of algorithm.
- Number of lines of code that are getting executed.
- How many such lines of codes executed.
running time = # of lines of code executed.

1. Initialization steps we said i=1 and j=1 two operations.
2. we have a comparison, assignment, and increment a variable.  which is three operations.
3. To increment k we have fourth operation which is in for loop.
* n iterations of for loop we have 4 operations.

Running time for merge:
a. upshot: 4n +2.
running time of merge on array of m number is <= 4m + 2
* loop iterations.

* Key questions:
* how many lines of code does merge sort require? analyzing merge sort seems a lot more intimidating, because if it keeps spawning off these recursive * versions of itself. so the number of recursive calls, the number of things we have to analyze, is blowing up exponentially as we think.
- 

Logarithm 1024 = 10

logarithm is much much smaller.
f(n) = log n(to base 2) is much smaller.


Guiding Principle #1:
++++++++++++++++++++
1. Worst case analysis: our running time bound holds for every input of length n.
2. As opposed to:
- Average case analysis
- Bench marks : Meaning one agrees up front about some set say ten or twenty, benchmark inputs which are thought to represent practical or typical inputs for the algorithm.
- now both average case analysis and benchmarks are useful in certain settings, but for them to make sense, you have to have domain knowledge.
* Both of the above methods require domain knowledge.
- Average case analysis and benchmarks are useful in certain settings, but for them to make sense, you really have to have domain knowledge about your problem. You need to have some understanding of what inputs are more common than others, what inputs better represents typical inputs than others.
- By contrast, in worst case analysis by definition you're making absolutely no assumptions  about where the input comes from. So, as a result, worst case analysis is particularly appropriate for general purpose sub-routines.
- subroutines that you design. Find having any knowledge of how they will be used or what kind of inputs they will be used on.
- Another bonus of doing worst case analysis, as we will in this course its usually mathematically much more attractable than trying to analyze the average performance of an algorithm under some distribution over input or to understand  the particular behavior of an algorithm on a particular set of benchmark inputs.
- This mathematical tractability was reflected in our merge sort analysis, where we had no prior goal of analyzing the worst case, per se. 

Guiding Principle #2:
+++++++++++++++++++++
1. When we analyze algorithms, we won't worry unduly about small constant factors or lower order terms. We saw this philosophy at work very early on in our analysis of merge sort.
- When we discussed the number of lines of code that the merge subroutine requires. We first upper bounded by 4m plus two. for an array of length m, and then we said, eh, let's just think about it as 6m instead. Let' have a simpler, sloppy upper-bound and work with that. So, that was already an example of not worrying about small changes in the constant factory.
- Now the question you should be wondering about is, why do we do this and can we really get away with it?
* So the first motivation is clear, and we used it already in our merge sort analysis. Which is simply way easier mathematically, if we don't have to, precisely pin down what the constant factors and lower order terms are.
* The second justification is a little less obvious, but is extremely important.
- So, we claim that, given the level at which we are describing and analyzing algorithms in this course, it would be totally inappropriate to obsess unduly about exactly what constant factors are.
- Recall out discussions of the merge subroutine, We wrote that subroutine down in pseudocode, and we gave it analysis of 4m plus two on the number of lines of code executed, given an input of length m. We also noted that, it was somewhat ambiguous exactly how many lines of code we should count it as, depending on how you count loop increments and so on.
- Even there it's small constant factors could creep in given the under specification of the pseudo code. Depending on how that pseudo code gets translated into an actual program language like C or Java. you will see number of lines of code deviate even further, not but a lot but again by small constant factors. 
- When such a program is then compiled down into machine code, you'll see the number of lines of code deviate even further, not but a lot but again by small constant factors.
- When such a program is then compiled down into machine code, you'll see even greater variance depending on the exact processor, the compiler, the compiler optimizations, the programming implementation, and so on. So to summarize, because we are going to describe algorithms at a level. That transcends any particular programming language. It would be in appropriate to specify precise constants. 
- The precise constants where ultimately determined by more machine dependent aspects like who the programmer is, what the compiler is, what the processor is, and so on. 
- And now the third justification is frankly, we're just going to be able to get away with it.
- That is , one might be concerned that ignoring things like small constant factors leads us astray. That we wind up deriving results which suggest that an algorithm is fast when it's really slow in practice or vice versa.
- And the problems we discuss in this course we'll get extremely accurate predictive power. Even though we wont be keeping track of lower terms and constant factors. When the mathematical analysis we do suggests that an algorithm is fast, indeed it will be. When it suggests that it's not fast, indeed that will be the case. So we will loose a little bit of granularity of information. But we don't loose in what we really care about which is accurate guidance about what algorithms are gonna be faster than other.
- so the first two justifications, i think are pretty self evident. 
- This third justifications is more of an assertion, but it's one we will be baking up over and over again as we proceed thorugh this course.
- Constant factors are important in practice, obviously for crucial programs the constant factors are hugely important.
- if you are running the crucial loop, your start up's survival depends on, by all means optimize the constant like crazy. 
- The point is just that understanding tiny constant factors in the analysis is an inappropriate level of granularity for the kind of algorithm analysis we are doing in this course.

![image](https://github.com/user-attachments/assets/9de65d6c-f56c-4887-8618-2f850ccbb3f8)


Guiding Principle #3:
++++++++++++++++++++
* Asymptotic Analysis:
-> We will focus on large input sizes. 
- The performance of an algorithm as the size N of the input grows large, that is, tends to infinity. Now this focus on large input size is it was already evident when we interpreted our bound on merge sort. 
- So, how did we describe the bound on the merge sort?
- oh, well, it needs a number of operations proportional, a constant fact or times in log n.
- And we very cavalierly declared that this was better than any algorithm which has quadratic dependence of its running time on the number of operations.
- So for example, merge sort is better, faster algorithm than something like insertion sort, without actually discussing the constant factors at all. 
- so mathematically. We are saying the running time of merge sort, which we know we can represent as the function. 
                **6n log base 2 of n + 6n is better than any function which has a quadratic dependence on n. 
- Even with a small constant like lets say 1/2 n squared which might roughly be the running time of insertion sort. And thisis a mathematical statement that is true if and only if n is sufficiently large once n grows large it is certainly true that the expression on the left is smaller than the expression onthe right but for small n the sp

- 6n log base 2 n + 6 is better than any function which is quadratic dependence on n. Even one with a small constant like  lets say 1/2n squared which might roughly be the running time of insertion sort. And this is a mathematical statement that is true if and only if n is sufficiently large once n grows large it is certainly true that the expression on the left is smaller than the expression on the right but for small n.
- n the expression on the right is actually going to be smaller because of the smaller leading term so in saying that merge sort is superior to insertion sort the bias is that we are focusing on problems with a large n so the question you should have is that reasonable is that a justified assumption to focus on large input sizes and the answer is certainly yes. So the reason we focus on large input sizes is because, frankly, those are the only problems which are even, which are at all interesting. if all you need to do is sort 100 numbers, use whatever method you want, and its gonna happen instantaneously on modern computers. You don't need to know say the divide and conquer paradigm, if all you need to do is sort 100 numbers. so one thing you might be wondering is if, with computers getting faster all the time according to moore's law, if really, it doesn't even matter to think about algorithmic analysis, if eventually all problem sizes will just be trivially solvable on super fast computers. But, in fact, the opposite is true. Moore's law, with computers getting faster, actually says that our computational ambitions will naturally grow.
- we naturally focus on ever larger problem sizes. And the gulf between an n squared algorithm and an m log n algorithm will become ever wider.
- only big problems are interested.
- A different way to think about it is in terms of how much bigger a problem size you can solve. As computers get faster. If you are using an algorithm with a running time which is proportional to the input size then the computers get faster by a factor of four then you can solve problems what are factor of four or larger.
- whereas if you are using an algorithm whose running time is proportional to the square of the input size then a computer gets faster by a factor of four, you can only solve double the problem size and welll see even starker examples in this gulf.
- 
![image](https://github.com/user-attachments/assets/8db9ea50-3f91-4b8f-a933-04afebf1fc63)

![image](https://github.com/user-attachments/assets/b92e15c1-b4ee-47da-bdf9-8cbe9b08c1af)
![image](https://github.com/user-attachments/assets/172ef32c-03d5-42fd-b926-d4968a37c130)

What is a fast algorithm?
++++++++++++++++++++++++
This course: Adopt these three biases as guiding principles:
-> Fast Algorithm ~~ worst case running time grows slowly with input size.

So on the left hand side is clearly what we want. Okay, we want algorithms which run quickly if we implement them. And on the right hand side is a proposed mathematical surrogate of a fast algorithm. 

Right, the left hand side is a not a mathematical definition. The right hand side is, as well become clear in the next set of lectures. So we're identifying fast algorithms, which those that have good asymptotic running time which grows slowly with the input size.
- Now what would we want from a mathematical devinition> We'd want a sweet spot. On one hand we want something we can actually reason about. This is why we zoom out and suint and ignore things like constant factors and lower terms.
- We can't keep track of everything. Otherwise we'd never be able to analyze stuff.
- on the other hand we don't want to throw out the baby with the bath water, we want to retain predictive power and this turns out this definition turns
-> Fast Algorithm ~~ worst case running time grows slowly with input size.


# Asymptotic Analysis:
- This is the language by which every serious computer programmer and computer scientist discusses the high level performance of computer algorithms.
- Analysis provides basic vocabulary for discussing the design and analysis in algorithms.
- More, it is a mathematical concept it is by no means math for maths sake.
- You will very frequently hear serious programmers saying that such and such code runs O(n) time, where such and such other code runs in O(n^2) n squared times.
- It is important to know what programmers mean when they make statements like that.
- The reason this vocabulary is so ubiquitous, is that it identifies a sweet spot for discussing the high level performance of algorithms.
- What is meant by that is, it is on the one hand coarse enough to suppress all of the details that you want to ignore. Details that depend on the choice of architecture, the choice of programming language, the choice of compiler and so on.
- On the other hand its sharp enough to be useful. In particular, to make predictive comparisons between different high level algorithmic approaches to solving a common problem. 
- This is going to be especially true for large inputs. And  remember as we discussed in some sense. Large inputs are the interesting ones. Those are the ones for which we need algorithmic enginuity.
- For example, Asymptotic analysis will allow us to differentiate between better and worse approaches to sorting. Better and worse approaches to multiplying two integers and so on. 
- Now most serious programmers if you ask them, what's the ideal with asymptotic analysis anyways? They'll tell you reasonably, that the main point is to suppress both leading constant factors and lower order terms. 
* Suppress leading constant factors and lower order terms. Now as we'll see there's more to aymptotic analysis than just these seven words here but long term, ten years from now, if you only remember seven words about asymptotic analysis I'll be reasonably happy if these are the seven words that you remember.
- So how do we justify adopting a formalism which essentially by definition "Suppress constant factors and lower order terms"
- Suppress constant factors and lower order terms.
- Well lower order terms basically by definition become increasingly irrelevant as you focus on large inputs.
- Well lower order terms basically by definition become increasingly irrelevant as you focus on larger inputs, which we have argued are the interesting inputs, theones where algorithmic ingenuity is important. As far as constant factors these are going to be highly dependent on the details of the environment, the compiler, the language and so on.
- As far as constant factors these are going to be highly dependent on the details of the environment, the compiler, the language and so on.

Importance: Vocabulary for the design and analysis of algorithms ( e.g., big-oh notation).
-> The reason this vocabulary is so ubiquitous, is that it identifies a sweet spot for discussing high level performance of algorithms.
![image](https://github.com/user-attachments/assets/a8ef8707-dcec-4446-8ca2-37f54be6ad84)

Asymptotic Analysis - High level idea: Suppress constant factors and lower order terms.
* Suppress constant factors and lower order terms
* Lower order terms: basically by definition become increasingly irrelevant as you focus on large inputs. Which as we've argued are the interesting inputs, the ones where algorithmic ingenuity is important.

![image](https://github.com/user-attachments/assets/ddbc7515-a9e0-44a1-9ae9-e7d61e156dc5)
Here's an example. Remember when we analyzed the merge sort algorithm? We gave an upper bound on its running time that was 6 times n log n plus 6n where n was the input length, the number of numbers in the input array. So, the lower order term here is the 6n.
- That's growing more slowly than nlogn we just drop that. And then the leading constant factor is the 6 so we suppress that as well after 2 suppressions we'r left with a much simpler expression nlogn.
- The terminology would then be to say that the running time of merge search is big o of nlogn. So in other words when you way that an algorithms is big O of some function what you mean is that after you drop the lower order terms and suppress the leading constant factor, you are left with the function f(n). 
![image](https://github.com/user-attachments/assets/7bea3589-0cb2-4371-8024-68b1720cfb93)

- So to be clear we are not asserting the constant factors never matter when you are designing an algorithm , analyzing algorithms. Rather, i'm just saying that when you think about high-level algorithmic approaches, when you want to make a comparison between fundamentally different ways of solving a problem. Asymptotic analysis is often the right tool for giving you guidance about which one is going to perform better, especially on reasonably large inputs. Now, once you've committed to a particular algorithmic solution to a problem of course you might want then work harder to improve the leading constant factor, perhaps even to improve the lower order terms.
- By all means, if the future of your startup depends on how efficiently you implement some particular set of lines of code, have at it. Make it as fast as you can. 


Four simple examples:
1. One Loop:
-Problem: Searching array A ocntain the integer t?
given A (array of length n) and t (an integer)
for i = 1 to n:
    if A[i] == t return True
return False

Question: What is the running time of an algorithm a- O(1), b-O(logn), c-O(n), d-O(nsquared - N62).
Answer: The answer is c, the O(n), or we would say that the running time of this algorithm is linear in the input length n.
- Why is that? Well let's think about how many operations this piece of code is going to execute. Actually, the lines of code executed is going to depend on the input.
- It depends on whether or not the target t is contained in the array a, and if so, where in the array a it lies.
- But, in the worse case, this code will do an unsuccessful search. 
- T will not be in the array and the code will scan through the entire array A and return False. 
- The number of operations then is a constant.
- There's some initial setup perhaps and may be it's an operation to return this final boolean value, but outside of that constant which will get suppressed in the big  annotation, it does a constant number of operations per entry in the array.
- And you could argue about what the constant is, if it's 2, 3, 4 operations per entry in the array, but the point is whatever that constant is 2, 3, or 4 it gets conveniently suppressed by the big o notation. So as a result total number of operations will be linear in n, and so the Big O notation will just be O(n).
 
![image](https://github.com/user-attachments/assets/c7557e6e-72be-43d6-8a19-7eb0b415da45)

The total number of operations is big oh of n  is O(n):
Example 2 Two loops:
+++++++++++++++++++
Given A, B (arrays of length n ) and t an integer [ does A or B contain t?]
![image](https://github.com/user-attachments/assets/7ee076ae-ad7a-4930-869f-2a148f02248b)

We actually count the number of operations it won't be exactly the same as the last time it will be roughly twice as many operations.
- As the previous piece of code. That's because we have to search two different arrays, each of length n. So what ever work we did before. We now do it twice as many times. of course, that two (2 O(n)) being constant independent of the input length n, is going to get suppressed once passed a big o notation. So this like the previous algorithm, is a liner time algorithm. It has running time big O of n.
- Let's look at a more interesting example of two loops where rather than processing each loop in sequence they're going to be nested.
- In particular let's look at the problem of searching whether two given input arrays each of length n contain a common number.
- The code that we are going to look at for solving this problem is the most straightforward one you can imagine where we just compare all possibilities.
- so for each index i into the array a and each index j into the array b, we just see if A [i] is the same number as B[j]. if it is we will return true. else if we exhaust all of the possibilities without ever finding equal elements then we are save in returning false.
- 
![image](https://github.com/user-attachments/assets/c50e65be-1fc1-4be0-9344-8ae504574b3a)

- This time, the answer has changed. For this piece of code, the running time is not big O of n, but it is Big O of n squred.
- So we might also call this a quadratic time algorithm.
- so this is one of those kinds of algorithms where, if you double the input length. Then the running time of the algorithm will go up by a factor of 4 rather than by a factor of 2 like in the previous two pieces of code.
- 
Example : Two nested loops:
++++++++++++++++++++++++++
Problem: Does array A have duplicate entries?
given array A of length n
for i - 1 to n:
    for h = i +1 to n
       if A[i] == A[j] return True

return False

Question is running time?
a O(1), B: O(logn)
C:O(n), DO(n^2) (n squared).

Explanation: This piece of code above is also has a quadratic running time. So what i hope was clear. 
Whatever the running time of this piece of code is. It is proportional to the number of iterations of this double for loop. Like in all the examples, we do constant work per iteration.

We don't care about the constant. It gets suppressed by the big o notation.
so, all we gott a do is figure out how many iterations thee are of this double for loop. My clam is that there is roughly n squred over two iterations of this double for loop.

#Big Oh Notation and Asymptotic Analysis
* Big Oh notation concerns functions defined on the positive integers, we'll call it T(n).
* T(n) is the worst case running time of an algorithm, as a function of the input size, n. So the question I wanna answer for you is that what does it mean when we say a function T(n), is big oh of f(n) or
* For starters let's begin with an english definition. What does it mean for a function to be a big-oh of f(n)?
=> It means for eventually for all sufficiently large values of n, it's bounded above by a constant multiple of f(n).
![image](https://github.com/user-attachments/assets/a272e0f2-cd5d-478b-933d-e9f04a025e0f)

![image](https://github.com/user-attachments/assets/ffc6f16e-35f3-44d2-836f-e08f7655d073)

# Big Oh English Definition:
* Big oh notation concerns functions defined on the positive integers, we'll call it T(n). We are gonna be concerned about the worst case running time of an algorithm, as a function of the input size n. So, the question i wanna answer for you in the rest of this vide, is what does it mean when we say a function, T(n) is big oh of f(n). or hear f(n) is some basic function.
* T(n) is big oh of f(n). Here, f(n) is some basic function, like for example n log n.
f(n)  = nlogn.
* For starts what does it mean for a function to be big oh of f(n)? it means eventually for all sufficiently large values of n, it is bounded above by a constant multiple of f(
* It means for a function to be big oh of f(n), it means eventually for all sufficiently large values of n, it is bounded above by a constant multiple of f(n). Let's think about it in couple other ways. So next i'm gonna translate this English definition into picture and then i will translate it into formal mathematics.

![image](https://github.com/user-attachments/assets/ec9cd091-5d15-4ee1-9591-9d6948a6885c)

![image](https://github.com/user-attachments/assets/4a9f5d53-8a73-4cf7-aa84-988714b5b911)
In the english definition, c obviously quantifies the constant multiple of f(n), and n0 is quantifying sufficiently large, that's the threshold beyond which we insist that, c times f(n) is an upper bound of T(n).

We insist that c times f(n) is upper bound on T(n). 
* That's the formal definition, the way to prove that something's bigger of f(n) you exhibit these two constants c and n0 and it better be the case that for all n at least n0, c times f(n) upper-bounds T(n).
* One way to think about it if you're trying to establish that something is big oh of some function its like you are playing a game.
* These constants are independent of n. c and n0(not) are independent of n.

Number of examples:
+++++++++++++++++++
* These examples serve as a sanity check that the big o notations doing what it's intended purpose is. namely to suppress low order factors and low order terms. Obviously, these simple examples will also give us some facility with the definition. 

Claim:
![image](https://github.com/user-attachments/assets/cd7e9e49-17b6-4adc-9e31-77519971a81a)

As far as you know, what this claim is saying, it's just saying, big Oh notation really suppress constant factors and lower order terms.
- If you have a polynomial then all you have to worry about is what is the highest power in that polynomial and that dominates its growth as "n" goes to infinity. 
- So recall how one goes about showing that one function is big o of another. The whole key is to find this pair of constants, c and n 
![image](https://github.com/user-attachments/assets/0eb1c05b-6b48-4908-a294-e69e513484ae)

![image](https://github.com/user-attachments/assets/9b074c83-ca33-4bb0-bbbf-4d0e5c2e0c6b)

Proof by contradiction. 
for every k>=1, n to the power of k is not O(n to the power of k-1)
proof by contradiction: Something is not big O of something else? the most frequently useful proof method is gonna be by contradiction. So, remember, proof by contradiction, you assume what you'er trying to establish is actually false, and from that you do a sequential logical steps, culminating in something which is just patently false.
* suppose n to the power of k is big O of n to the power of (k-1).
* The opposite of what we're trying to prove. What would that mean? well, we just referred to the definition of Big O notation. If in fact n to the power of k hypothetically were big O of n to the power of (k-1) then by definition there would be two constants, a winning strategy if you like would be c and n not.
* Such that for all sufficiently large n we have a constant multiple c times n to the power k-1.
* 
![image](https://github.com/user-attachments/assets/d86eace8-0b8c-4a15-81d3-21a9d47273ae)

# Big Omega and Theta - Part 1:
* Formal treatment of aymptotic notation.
* We already discussed big O notation, which is by far the most important and ubiquitous concept that's part of asymptotic notation, but, for completeness, I do want to tell you about couple of close relatives of big O, namely Omega and Theta.

* If big O is analogous to less than or equal to, then omega and theta are analogous to greater than or equal to, and equal to respectively.
* The formal definition of omega notation closely mirrors to that of big O notation. We say that one function, T of N is big omega of another function, F of N, if eventually, that is for sufficiently large N, it's lower bounded by a constant multiple of F of N. And we quantify the ideas of a constant multiple and eventually in exactly the same was as before namely via explicitly giving two constants, C and N not, such that T of N is bounded below by C times F of N for all sufficiently large N. That is for all N atleast N not.
![image](https://github.com/user-attachments/assets/a58b5f64-3a8a-4bd1-a99f-fb333973a392)

# Theta Notation
* Theta notation is the equivalent of equals, and so it just means that the function is both Big O of F of Nand Omega of F of N. An equivalent way to think about this is that, eventually, T of N is sandwiched between two different constant multiples of F of N. 
* The two notations are equivalent, that is, one implies the other and vice versa. So what do i mean by T of N is eventually sandwiched between two multiples of F of N?
* 
![image](https://github.com/user-attachments/assets/6136a5fa-ac78-441e-9575-0e2da1225b6e)

![image](https://github.com/user-attachments/assets/7fe0c442-151c-4723-885c-55df681504f3)

![image](https://github.com/user-attachments/assets/94c5e913-f8ac-464d-9796-09d97f709b20)

# Little Oh notation
* In contrast to big oh notation, big Oh notation is a less than or equal to type relation, little O is strictly less than relation. 
* So intuitively, it means that one function is growing strictly less quickly than another. So formally we say that a function T of N is little O of F of N, if and only if for all constants C, there is a constant N no beyond which T of N is upper bounded by this constant multiple C times by F of N.

Examples:
++++++++
![image](https://github.com/user-attachments/assets/fb308264-8a4d-4b95-94b8-c1c247a91139)

![image](https://github.com/user-attachments/assets/5b9664db-43a6-49b3-a8c5-90f7dce61fd2)

![image](https://github.com/user-attachments/assets/ac6e9c4d-39ab-45f1-89b2-3a6d3c36c0f6)

![image](https://github.com/user-attachments/assets/2348080c-c7a3-43d3-901a-d2f220193a26)

# Asymptotic Analysis
* In mathematical analysis, asymptotic analysis, also known as asymptotics, is a method of describing limiting behavior.
- As an illustration, suppose that we are interested in the properties of a function f(n) as n becomes very large. If f(n) = nsqured  + 3n, then as n becomes very large, the term 3n becomes insignificant compared to n squred. The function f(n) is said to be asymptotic equivalent to n squre, as n -> infinity.

- f( n) is asymptotic to n square.

# O(n log n) Algorithm for counting inversions 1 - part 1

* Apply divide and conquer algorithm.
- Extend the merge sort algorithm to solve a problem involving counting the number of inversions of an array.
- The divide and conquer paradigm.
1. Divide into smaller sub problems.
2. conquer via recursive calls.
3. Combine the solutions to the subproblem into one problem.

Generally the largest amount of ingenuity happens in the third step. 
How do you actually quickly combine solutions to subproblems into one of the original problem.

Problem1: Counting inversions1: 
![image](https://github.com/user-attachments/assets/f2ce7186-30bd-40b0-b9e1-db30c5f035b4)
![image](https://github.com/user-attachments/assets/87279da2-d050-4fd9-8dbd-15bf465dc0af)
![image](https://github.com/user-attachments/assets/c9c066da-1653-49f2-9a2f-29cb39a4f432)

The divide and conquer algorithm:
1. divide into smaller sub problems
2. conquer the subproblems using recursive calls.
- Of course, it's not quite as easy as just doing these two steps. Dividing the problem, and then solving the sub problems recursively. Usually, you have some extra cleanup work after the recursive calls, and to stitch together the solutions to the sub problems into one for the big problem, the problem that you actually care about. Recall, for example, in merge sort, after our recursive calls, the left half of the array was sorted, the right half of the array was sorted, but  we will still had to stitch those together. Merge into a sorted version of the entire array. So the step is to combine. The solutions to the subproblem into one problem. Generally, the largest amount of ingenuity happens in the third step.

3. Combine solutions of subproblems into one solution for the original problem.
![image](https://github.com/user-attachments/assets/9d368e3c-cb17-43fc-83d1-ae8dba481e70)
- There are one, two, and three crossing line segments.
- And these are exactly in correspondence with the three inversions.
- we found earlier: (3,2), (5,2), and (5,4)
Motivation: Numerical similarity measure between two ranked lists.
For collaborating filtering)
"Collaborating Filtering").

- Lets now turn our attention to the problem of computing the number of inversions of any array as quickly as possible. So one option that is certainly available to us is the brute force algorithm. Andy by brute force i just mean, we could setup a double for loop. One which goes through I , one which goes through j bigger than i and we just check each pair i j individually with i less than j whether that particular array entities AI an AI is inverted and if it is then wee add it to our running count. An then wee return the final count at the end of the double for loop.

* Number of inversions of an array as quickly as possible. So one option that is certainly available to us is the brute force algorithm. And by brute force i just mean we could set up a double for loop. One which goes through i , one which goes through j bigger than I, and we just check each pair IJ individually with I less than J whether that particular pair of array entities AI and AI is inverted and if it is then we add it to our running count. And then we return the final count at the end of the double for loop. 
* We just observed, there's N squared or a quadratic number of potential inversions so this algorithms almost going to run in time quadratic in the array link. 
* Remember the mantra of any good algorithm designer. Can we do better?
* the answer is yes and the method we will be using, divide and conquer.
* The way in which we'll divide will be motivated directly by merge sort, where we recursively separately on the left and the right half of the array. We're gonna do the same thing here.
* To understand how much progress we can make purely using recursion let's classify the inversions of array into one of three types. So suppose we have an inversion of an array I, J and remember in an inversion you always have I less than J.
Key idea#1: Divide and Conquer:
++++++++++++++++++++++++++++++++
Call an inversion (i, j) with i < j
left if i,j <= n/2
right if i,j >= n/2
split if i <= n/2 < j
![image](https://github.com/user-attachments/assets/4f3bcb82-80cd-4cd6-955a-cb02f8887cca)

![image](https://github.com/user-attachments/assets/769f9812-b24d-4e79-9698-74c536d4b9e5)

High Level Description of the algorithm:
count(array A, length n)
    if n =1 return 0
    else:
       x =count(1st half of A, n/2)
       y =count(n/2, 2nd half of A)
       z = count split inv(A,n)=> Currently unimplemented.
    return x+y+z
Goal: implement count split inversion in linear (O(n))
![image](https://github.com/user-attachments/assets/69302b3d-ecde-4518-939c-80ac1ea6161e)

Second part of the array contains the numbers one up to N over two, that has quadratic number of inversions.

- all of which are split. So, what we're attempting to do here is count up a quadratic number of things using only linear time. Can it really be done?
- So far, we've developed a divide and conquer approach to counting the number of inversions of an array, so we're gonna split the array in two parts, recursively count inversions on the left and on the right.
- We've identified the key challenge as counting the number of split inversions quickly.
- where a split inversion means that earlier indexes in the left half of the array, the second indexes in the right half of the array. These are precisely inversions that are going to be missed by both of our recursive calls. 
https://itzsyboo.medium.com/algorithms-studynote-2-divide-and-conquer-counting-inversions-9e0899bc9e26

The Divide and Conquer:
1. Divide into smaller subproblems
2. Conquer via recursive calls.
3. Merge solutions of subproblems into one for the original prolem.

Take previous merging sort as an example, we split the list into two sub list recursively, sort each of them in turn, and interleave both results appropriately to obtain the sorted versions of the given list.
![image](https://github.com/user-attachments/assets/5e62cd85-f06e-4b19-816e-6a1375400e71)

Counting Inversions:
- Here is another problem using divide and conquer. First of all, inversions aree pairs of numbers, ina disordered list, where the larger of the two is to the left of the smaller.
- What we have to do is to return the number of inversions in the input list.
Input: array A containing the numbers 1,2,3,.. n in some arbitrary order.
output: number of inversions = number of pairs (i, j) of array indices with i<j and A[i] > A[j]

Brute-force
using two “for” loop, making it θ(n²) time complexity

Divide and Conquer
We can certainly do better than the brute-force approach by divide and conquer. Here, we divide the inversion (i, j) into 3 different groups:

Left inversion: if i, j<n/2
Right inversion: if i, j>n/2
Split inversion: if i ≤ n/2 <j
The first two can be compute recursively. However, the split inversion needs separate subroutine. After combine the number of inversions of the three groups, we can get the total number. The steps can be represented as follow:

Count(array A, length n)
    if n = 1, return 0
    else
        X = Count(1st half of A, n/2)
        Y = Count(2nd half of A, n/2)
        Z = CountSplitInv(A,n)
    return X+Y+Z

Proof of induction meaning: A proof of induction is a mathematical technique that shows a statement is true for all values of a natural number.
Base case: Prove that the statement is true for the initial value of n, usually 0 or 1.
Induction hypothesis: Assume that the statement is true for some value k.
induction step: prove that the statement is true for n = k+1 by using the fact that is true for n =k







    


























    