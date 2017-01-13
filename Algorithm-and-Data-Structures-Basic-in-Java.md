# Algorithm Basics
## Algorithm Complexity
Space Complexity: represents the amount of memory space required by the algorithm in its life cycle.
Time Complexity: represents the amount of time required by the algorithm to run to completion.

## Asymptotic Notations
* Ο(n): the upper bound of an algorithm's running time.
* Ω(n): the lower bound of an algorithm's running time.
* θ(n): both the lower bound and the upper bound of an algorithm's running time.

## Greedy Algorithms
Greedy algorithms try to find a localized optimum solution, which may eventually lead to globally optimized solutions. However, generally greedy algorithms do not provide globally optimized solutions.

Examples
Most networking algorithms use the greedy approach. Here is a list of few of them −

* Travelling Salesman Problem
* Prim's Minimal Spanning Tree Algorithm
* Kruskal's Minimal Spanning Tree Algorithm
* Dijkstra's Minimal Spanning Tree Algorithm
* Graph - Map Coloring
* Graph - Vertex Cover
* Knapsack Problem
* Job Scheduling Problem

## Divide and Conque
1. Divide/Break: Keep on dividing the problem in hand to smaller sub-problems, eventually reach a stage where no more division is possible. 
1. Conquer/Solve: Solve those "atomic" smallest possible sub-problem (fractions) **independently**. 
1. Merge/Combine: Merge the solution of all sub-problems, finally obtain the solution of an original problem.

Examples
The following computer algorithms are based on divide-and-conquer programming approach −

* Merge Sort
* Quick Sort
* Binary Search
* Strassen's Matrix Multiplication
* Closest pair (points)

## Dynamic Programming
1. Divide problem into smaller overlapping sub-problem.
1. Achieve an optimum solution by using an optimum solution of smaller sub-problems.
1. Use memorization (reuse the results of sub-problems).

In contrast to greedy algorithms, where local optimization is addressed, dynamic algorithms are motivated for an overall optimization of the problem.

In contrast to divide and conquer algorithms, where solutions are combined to achieve an overall solution, dynamic algorithms use the output of a smaller sub-problem and then try to optimize a bigger sub-problem. Dynamic algorithms use memorization to remember the output of already solved sub-problems.

Example
The following computer problems can be solved using dynamic programming approach −

* Fibonacci number series
* Knapsack problem
* Tower of Hanoi
* All pair shortest path by Floyd-Warshall
* Shortest path by Dijkstra
* Project scheduling

Dynamic programming can be used in both top-down and bottom-up manner.


# Data Structures Basics



***
# Java collections


# Searching and Sorting
## Binary Search

## Recursion

## Bubble Sort

## Merge Sort

## Quick Sort


# Maps and Hashing



# Trees


# Graphs



***
# Credit
tutorials point [Data Structure and Algorithm](https://www.tutorialspoint.com/data_structures_algorithms/index.htm)

Udacity [Technical Interview](https://classroom.udacity.com/courses/ud513/lessons/7174469398/concepts/71212749920923#)