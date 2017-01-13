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
## Data Type
* Built-in Data Type
* Derived Data Type

## Basic Operations
* Traversing
* Searching
* Insertion
* Deletion
* Sorting
* Merging

## List-based collections
###**Array**
####Definition:
- Stores data elements based on an sequential, most commonly 0 based, index.
- Based on [tuples](http://en.wikipedia.org/wiki/Tuple) from set theory.
- They are one of the oldest, most commonly used data structures.  
  
####What you need to know:
- Optimal for indexing; bad at searching, inserting, and deleting (except at the end).
- **Linear arrays**, or one dimensional arrays, are the most basic.
  - Are static in size, meaning that they are declared with a fixed size.
- **Dynamic arrays** are like one dimensional arrays, but have reserved space for additional elements.
  - If a dynamic array is full, it copies it's contents to a larger array.
- **Two dimensional arrays** have x and y indices like a grid or nested arrays.  
  
####Big O efficiency:
- Indexing:         Linear array: O(1),      Dynamic array: O(1)
- Search:           Linear array: O(n),      Dynamic array: O(n)
- Optimized Search: Linear array: O(log n), Dynamic array: O(log n)
- Insertion:        Linear array: n/a        Dynamic array: O(n)
  

###**Linked List**
####Definition: 
- Stores data with **nodes** that point to other nodes.
  - Nodes, at its most basic it has one datum and one reference (another node).
  - A linked list _chains_ nodes together by pointing one node's reference towards another node.  

####What you need to know:
- Designed to optimize insertion and deletion, slow at indexing and searching.
- **Doubly linked list** has nodes that reference the previous node.
- **Circularly linked list** is simple linked list whose **tail**, the last node, references the **head**, the first node.
- **Stack**, commonly implemented with linked lists but can be made from arrays too.
  - Stacks are **last in, first out** (LIFO) data structures.
  - Made with a linked list by having the head be the only place for insertion and removal.
- **Queues**, too can be implemented with a linked list or an array.
  - Queues are a **first in, first out** (FIFO) data structure.
  - Made with a doubly linked list that only removes from head and adds to tail.  

####Big O efficiency:
- Indexing:         Linked Lists: O(n)
- Search:           Linked Lists: O(n)
- Optimized Search: Linked Lists: O(n)
- Insertion:        Linked Lists: O(1)  

### Stack


### Queue



###**Hash Table or Hash Map**
####Definition: 
- Stores data with key value pairs.
- **Hash functions** accept a key and return an output unique only to that specific key. 
  - This is known as **hashing**, which is the concept that an input and an output have a one-to-one correspondence to map information.
  - Hash functions return a unique address in memory for that data.

####What you need to know:
- Designed to optimize searching, insertion, and deletion.
- **Hash collisions** are when a hash function returns the same output for two distinct inputs.
  - All hash functions have this problem.
  - This is often accommodated for by having the hash tables be very large.
- Hashes are important for associative arrays and database indexing.

####Big O efficiency:
- Indexing:         Hash Tables: O(1)
- Search:           Hash Tables: O(1)
- Insertion:        Hash Tables: O(1)  


###**Binary Tree**
####Definition: 
- Is a tree like data structure where every node has at most two children.
  - There is one left and right child node.

####What you need to know:
- Designed to optimize searching and sorting.
- A **degenerate tree** is an unbalanced tree, which if entirely one-sided is a essentially a linked list.
- They are comparably simple to implement than other data structures.
- Used to make **binary search trees**.
  - A binary tree that uses comparable keys to assign which direction a child is.
  - Left child has a key smaller than it's parent node.
  - Right child has a key greater than it's parent node.
  - There can be no duplicate node.
  - Because of the above it is more likely to be used as a data structure than a binary tree.

####Big O efficiency:
- Indexing:  Binary Search Tree: O(log n)
- Search:    Binary Search Tree: O(log n)
- Insertion: Binary Search Tree: O(log n) 


***
# Java collections


***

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
# Reference
- tutorials point:

  - [Data Structure and Algorithm](https://www.tutorialspoint.com/data_structures_algorithms/index.htm)

  - [Java - Collections Framework](https://www.tutorialspoint.com/java/java_collections.htm)

- Udacity

  - [Technical Interview](https://classroom.udacity.com/courses/ud513/lessons/7174469398/concepts/71212749920923#)

- Princeton

  - [Algorithms and Data Structures Cheatsheet](http://algs4.cs.princeton.edu/cheatsheet/)

- TSiege github

  - [Tech Interview Cheat Sheet](https://gist.github.com/TSiege/cbb0507082bb18ff7e4b)

- [Big O cheat sheet](http://bigocheatsheet.com/)

- Reddit
  - [cheat sheets](https://www.reddit.com/r/learnprogramming/comments/3gpvyx/algorithms_and_data_structures_cheat_sheets/)

- Java collection tutorial
  - [Java List Collection Tutorial and Examples](http://www.codejava.net/java-core/collections/java-list-collection-tutorial-and-examples)

  - [Java Queue Collection Tutorial and Examples](http://www.codejava.net/java-core/collections/java-queue-collection-tutorial-and-examples)

- GeekforGeeks
  - [data structures](http://www.geeksforgeeks.org/data-structures/)
  - [Java programming language](http://www.geeksforgeeks.org/java/)