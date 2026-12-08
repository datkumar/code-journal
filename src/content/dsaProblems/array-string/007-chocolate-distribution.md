---
title: Chocolate Distribution
ds: [array]
techniques: [sorting, sliding-window]
level: 1
links:
  [https://www.geeksforgeeks.org/problems/chocolate-distribution-problem3825/1]
---

## Problem Statement

Given an array `arr[]` of $n$ positive integers where each element represents the number of chocolates present in that packet, your task is to distribute the chocolate packets between $m$ students $(m \leq n)$ such that:

- Each student gets exactly **one packet**
- The **difference** between **maximum** number of chocolates given to a student and **minimum** number is **as small as possible**

Return that smallest possible difference as answer

```txt title="Examples"
Input: arr = [3, 4, 1, 9, 56, 7, 9, 12], m = 5
Output: 6
Explanation: The minimum difference between maximum chocolates and minimum chocolates is 9 - 3 = 6 by choosing m packets as [3, 4, 9, 7, 9]

Input: arr = [7, 3, 2, 4, 9, 12, 56], m = 3
Output: 2
Explanation: The minimum difference between maximum chocolates and minimum chocolates is 4 - 2 = 2 by choosing m packets as [3, 2, 4]

Input: arr = [3, 4, 1, 9, 56], m = 5
Output: 55
Explanation: With 5 packets for 5 students, each student will receive one packet, so the difference is 56 - 1 = 55
```

## Brute-force

- We generate **all possible subsets** of size $m$ from $n$ elements i.e. $^nC_m$
- For each subset generated, we have to iterate through its $m$ elements to find the difference between its max and min elements

Overall, the **time complexity** is around $O(^nC_m \cdot m)$

| Metric | Complexity         |
| ------ | ------------------ |
| Time   | $O(^nC_m \cdot m)$ |
| Space  | $O(1)$             |

## Sorting + Sliding-Window

> Sorting brings similar value elements adjacent. Similar value elements being adjacent means the difference between the max and min elements of a subarray taken from it would also be as small as possible

```txt
Sort the array

Maintain window of size 'm'
Iterate by moving window one element ahead at a time till we reach end of array:
    At each window, check difference between first (min) and last element (max)
    Update minimum difference if current window's difference is lower

return the minimum difference
```

<details>
<summary><strong>C++ Implementation Code</strong></summary>

```cpp title="Sorting + Sliding-Window"
int findMinDiff (vector<int> &arr, int m) {
    sort(arr.begin(), arr.end());

    int L = 0;
    int R = L + (m - 1);
    int minDiff = arr[R] - arr[L];

    while (R < arr.size()) {
        int currDiff = arr[R] - arr[L];
        if (currDiff < minDiff) {
            minDiff = currDiff;
        }
        L++, R++;
    }
    return minDiff;
}
```

</details>

The time taken for sorting array is $O(nlogn)$ and the window slides ahead $n-m+1$ times

**Total time** $= O(n \cdot logn) + O(n-m+1) \implies O(n \cdot logn)$

| Metric | Complexity        |
| ------ | ----------------- |
| Time   | $O(n \cdot logn)$ |
| Space  | $O(1)$            |
