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

** Key questions:
how many lines of code does merge sort require? analyzing merge sort seems a lot more intimidating, because if it keeps spawning off these recursive versions of itself. so the number of recursive calls, the number of things we have to analyze, is blowing up exponentially as we think.
- 

Logarithm 1024 = 10

logarithm is much much smaller.
f(n) = log n(to base 2) is much smaller.



    