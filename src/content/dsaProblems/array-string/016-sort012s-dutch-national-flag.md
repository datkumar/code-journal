---
title: Sort array of 0s, 1s, 2s  (Dutch National Flag)
ds: [array]
techniques: [special-algo]
level: 2
links:
  [
    https://leetcode.com/problems/sort-colors/description/,
    https://www.geeksforgeeks.org/problems/sort-an-array-of-0s-1s-and-2s4231/1,
  ]
---

## Problem Statement

Sort an array `arr[]` consisting of elements whose values are only either of $0$, $1$, $2$ in non-decreasing order

```txt title="Examples"
Input: arr[] = [0, 1, 2, 0, 1, 2]
Output: [0, 0, 1, 1, 2, 2]

Input: arr[] = [0, 1, 1, 0, 1, 2, 1, 2, 0, 0, 0, 1]
Output: [0, 0, 0, 0, 0, 1, 1, 1, 1, 1, 2, 2]
```

## Brute-force

Sort the array via normal sorting function, which is $O(n \cdot logn)$ time

## Count Occurrences

- First pass: Count the number of times $0$ and $1$ occur in the array (and remaining ones are all $2$)
- Second pass: Set the array elements as per respective counts to get final sorted array of elements

```cpp title="Counting Occurrences"
void sortColors (vector<int> &arr) {
    int zerosCnt = 0, onesCnt = 0;
    for (const int &x : arr) {
        if (x == 0) zerosCnt++;
        else if (x == 1) onesCnt++;
    }
    for (int i = 0; i < zerosCnt; i++) arr[i] = 0;
    for (int i = zerosCnt; i < (zerosCnt + onesCnt); i++) arr[i] = 1;
    for (int i = (zerosCnt + onesCnt); i < arr.size(); i++) arr[i] = 2;
}
```

| Metric | Complexity                |
| ------ | ------------------------- |
| Time   | $O(2n)$ ... two passes    |
| Space  | $O(1)$ ... constant space |

## Dutch National Flag algorithm

The [Dutch National Flag algorithm](https://en.wikipedia.org/wiki/Dutch_national_flag_problem) was proposed by Dijkstra for ordering an array of balls of 3 color variants. Being a Dutch computer scientist, he was referring to the 3 colors (red, white, blue) in the flag of Netherlands 🇳🇱

In this algorithm, we maintain 3 pointers `lo`, `mid`, `hi` that divide the array into 4 partitions:

- index `0` to `lo-1` should be contain all elements as `0`s
- index `lo` to `mid-1` should be contain all elements as `1`s
- index `mid` to `hi` is the unsorted part we are yet to process. Initially, entire array is this part
- index `hi+1` till end of array should contain all `2`s

Note that everything _before_ `mid` and everything _after_ `hi` is in its correct sorted place; we just have to process the unsorted part. At each step, we pick one element from unsorted part and place it into appropriate part

![Dutch National Flag algorithm](/code-journal/diagrams/dutch-national-flag.svg)

Initially, the entire array is the unsorted part from `mid` to `hi`; the other 3 parts are all empty. At each step, we will pick the first element of unsorted part i.e. `arr[mid]` and process it as follows based on its value. Alternatively, we could also start processing from end i.e. processing `arr[hi]` instead of `arr[mid]`

### Work as per picked element's value

- When the value at `arr[mid]` picked is `0`, it should go in the **first** partition, so we swap it with the first element of second part i.e. swapping `arr[mid]` with `arr[lo]`. Then we move both pointers `lo` and `mid` ahead one step to update the sorted parts

![Dutch National Flag operation for zero valued element](/code-journal/diagrams/dutch-national-flag-0.svg)

- When the value at `arr[mid]` picked is `1`, the **second** partition (having all `1`s) just has to grow by one element right, **no swaps** are needed. So we just move the `mid` pointer ahead one step

- When the value at `arr[mid]` picked is `2`, it should go in the **fourth** partition, so we swap it with the last element of unsorted part i.e. swapping `arr[mid]` with `arr[hi]`. The unsorted part now has decreased by one element from right, which (its last element now has become part of fourth partition). So we just move `hi` pointer behind by one step. Note that `mid` pointer stays as-is and the element currently at `mid` would be processed at next pass

![Dutch National Flag operation for two valued element](/code-journal/diagrams/dutch-national-flag-2.svg)

### Bounding conditions

The unsorted part is the closed interval `[mid, hi]`, which contains `hi - mid + 1` elements. The loop continues as long as at least one element remains in that part:

- **When `mid == hi`:** One unsorted element still remains at `arr[mid]`, so the loop **must** run. Depending on the value at of this element `0/1/2`, either `mid` increments or `hi` decrements, making `[mid, hi]` empty i.e. `(mid > hi)` and **terminating** the loop. Using `while (mid < hi)` would skip this final element and leave it unsorted when `arr[mid]` is `0` or `2`.
- **Why `mid` may never reach `(n-1)`:** If trailing elements at the end of the array are `2`s, `hi` moves left past them before `mid` ever gets there. Once `mid > hi`, every element from `0` to `n - 1` is accounted for in one of the sorted regions (`0`s, `1`s, or `2`s).
- **Empty array (`n == 0`):** `lo = 0`, `mid = 0`, `hi = -1`. Since `(0 <= -1)` is false, the loop does not execute and returns cleanly.

```cpp title="Dutch National Flag algorithm"
void sortColors (vector<int> &arr) {
    const int n = arr.size();
    int lo = 0, mid = 0, hi = n - 1;
    while (mid <= hi) {
        if (arr[mid] == 0) {
            swap(arr[lo], arr[mid]);
            lo++, mid++;
        } else if (arr[mid] == 1) {
            mid++;
        } else {  // arr[mid] is 2
            swap(arr[mid], arr[hi]);
            hi--;
        }
    }
}
```

Initially the entire array is unsorted part. At each step, we are picking one element from it and assigning it into respective part while adjusting bounds of partitions. The working unsorted array gets reduced by one element at each step, meaning overall we take $O(n)$ time for one pass of the array and processing all the elements

| Metric | Complexity                      |
| ------ | ------------------------------- |
| Time   | $O(n)$ ... single pass          |
| Space  | $O(1)$ ... just 3 pointers used |
