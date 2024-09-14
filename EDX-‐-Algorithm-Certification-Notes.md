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

- 



    