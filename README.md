# Practical 1: Sorting Algorithms

This practical implements Selection Sort, Bubble Sort, and Merge Sort, insertion sort, quick sort 
Each algorithm includes implementation, time complexity analysis (best, worst, and average cases), and execution time measurement.

# Practical 2: Linear Search

This practical implements the Linear Search algorithm with interactive user input.
It demonstrates:
- Implementation of linear search that returns the index of the target (or -1 if not found).
- Measurement of execution time using `time.perf_counter()`.
- Time complexity analysis (Best, Average, Worst cases).

Usage:
- Interactive: run the script and follow prompts to provide the list and target value.
- Demo: run the script with a demo flag (if provided in the script).
1. linear search 
2. binary search 

# PRACTICAL 3 : Min-Heap and Max-Heap Sort
Description:

This project implements Heap Sort in Python using heapq.

Min-Heap: Sorts elements in ascending order.
Max-Heap: Sorts elements in descending order.
Features
Takes user input for array elements.
Uses heapq.heapify() and heapq.heappop().
Measures execution time using time.perf_counter().
Displays time complexity.
Example

Min-Heap:

Input: 25, 14, 36, 85, 96
Output: [14, 25, 36, 85, 96]

Max-Heap:

Input: 25, 78, 89, 45, 56, 33
Output: [89, 78, 56, 45, 33, 25]
Complexity
Best Case: O(n log n)
Average Case: O(n log n)
Worst Case: O(n log n)
Space Complexity: O(n)
Requirements
Python 3
heapq and time modules (built-in)
Conclusion

The program demonstrates how Min-Heap and Max-Heap can be used to efficiently sort an array in ascending and descending order.

SUMMARY OF PRACT-4:

In this practical, we learned how to find the factorial of a number using two different methods: iterative and recursive. In the iterative method, we use a loop to multiply the numbers from 1 to the given number. In the recursive method, the function calls itself with a smaller value until it reaches the base condition. Both methods give the same factorial result, but they work in different ways.

CONCLUSION:

From this practical, we understood the difference between iterative and recursive approaches for solving a problem. Both methods are useful for calculating factorials, and this practical helped us understand how loops and recursion can be used to solve the same problem.

# PRACTICAL 7:Coin Change Problem Using Dynamic Programming

This project provides a Python solution to the Coin Change Problem using Dynamic Programming. The program determines the minimum number of coins required to make a given target amount from a set of available coin denominations.

The algorithm builds a dynamic programming table to store the minimum coins needed for every amount from 0 to the target value. By reusing previously computed results, it efficiently finds the optimal solution and avoids redundant calculations.

If the target amount can be formed, the program returns the minimum number of coins required. Otherwise, it returns -1 to indicate that no valid combination exists.

Features Efficient Dynamic Programming approach Finds the minimum number of coins required Handles impossible cases by returning -1 Simple and easy-to-understand Python implementation Complexity Time Complexity: O(n × amount) Space Complexity: O(amount) This project is useful for learning Dynamic Programming concepts, practicing algorithm design, and preparing for coding interviews.

summary of PRACT-5:

Summary:
The Knapsack Problem was implemented using Dynamic Programming to find the maximum value within a given weight capacity. DP stores solutions to smaller subproblems and uses them to build the final optimal solution.

Conclusion:
Dynamic Programming provides an efficient and optimal solution to the Knapsack Problem, reducing repeated calculations and improving performance compared with the recursive approach.

summary of pract-6:

summary:
The Matrix Chain Multiplication problem was successfully implemented using Dynamic Programming. The program accepts matrix dimensions from the user and finds the minimum number of scalar multiplications required.

conclution:
It also measures the execution time of the algorithm. The time complexity is O(n³) and the space complexity is O(n²). This approach efficiently determines the optimal order of matrix multiplication.

summary of pract-8:

summary:
The Matrix Chain Multiplication problem was successfully implemented using Dynamic Programming. The program accepts matrix dimensions from the user and finds the minimum number of scalar multiplications required. It also measures the execution time of the algorithm. The time complexity is O(n³) and the space complexity is O(n²). This approach efficiently determines the optimal order of matrix multiplication

conclution:
Depth-First Search is a graph traversal algorithm that explores a graph by going as deep as possible before backtracking. It is useful for path finding, graph traversal, cycle detection, and connectivity checking.

summary of pract-9:

summary:
Prim’s Algorithm is used to construct a Minimum Spanning Tree (MST) from a weighted undirected graph by selecting the minimum-weight edges. It connects all vertices with minimum total cost without forming cycles. The algorithm has a time complexity of O(V²), and the program calculates the execution time to analyze its performance.

conclution:
Prim’s Algorithm efficiently finds the Minimum Spanning Tree of a weighted graph by connecting all vertices using the minimum possible edge weights. It avoids cycles and produces a tree with minimum total cost. Thus, the algorithm helps optimize network connections and runs in \(O(V^2)\) time in this implementation.

##practical_10

___Summary
        Kruskal's Algorithm is a greedy algorithm used to find the Minimum Spanning Tree (MST) of a connected, weighted, undirected graph. It selects edges in             increasing order of weight and adds them without forming cycles. It continues until all vertices are connected with minimum total cost.
        
__Conclusion
        Kruskal's Algorithm is an efficient method for finding the Minimum Spanning Tree. It helps connect all vertices with the minimum possible cost without             creating cycles. It is widely used in network design, road construction, and communication systems.

##practical_11

___Summary
        Floyd-Warshall Algorithm is a dynamic programming algorithm used to find the shortest paths between all pairs of vertices in a weighted graph. It checks           all possible intermediate vertices and updates the shortest distances between every pair of vertices. It can handle both positive and negative edge                weights, but it does not support negative weight cycles.
        
____Conclusion
        Floyd-Warshall Algorithm is an efficient method for finding shortest paths between all pairs of vertices in a graph. It is useful in network routing,              transportation systems, and pathfinding applications.

##practical_12

____Summary
        The Travelling Salesman Problem (TSP) is an optimization problem in which a salesman must visit every city exactly once and return to the starting city.           The main objective is to find the shortest possible route with minimum total travel cost or distance.
        
____Conclusion
        The Travelling Salesman Problem is an important optimization problem used to find the shortest and most efficient route. It is widely used in                      transportation, delivery services, logistics, and route planning to reduce travel time and cost.

