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

