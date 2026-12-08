---
title: K-th Largest element
ds: [array, heap]
techniques: [heap, sorting, special-algo]
level: 2
links:
  [https://leetcode.com/problems/kth-largest-element-in-an-array/description/]
---

**Contents**:

- [Problem Statement](#problem-statement)
- [Sort the Array](#sort-the-array)
- [Using Heap](#using-heap)
  - [Using Max-Heap](#using-max-heap)
  - [Using Min-Heap (recommended)](#using-min-heap-recommended)
- [Quick-Select](#quick-select)
- [Counting-Sort](#counting-sort)

## Problem Statement

Given an integer array `nums[]` and an integer `k`, return the $k^{\text{th}}$ **largest** element in the array.

Note that it is the $k^{\text{th}}$ largest element in the **sorted order**, NOT the $k^{\text{th}}$ distinct element.

```txt title="Examples"
Input: nums = [3,2,1,5,6,4], k = 2
Output: 5

Input: nums = [3,2,3,1,2,4,5,5,6], k = 4
Output: 4
```

**Constraints**:

- $1 \leq k \leq$ `nums.length` $ \leq 10^5$
- $-10^4 \leq$ `nums[i]` $ \leq 10^4$

## Sort the Array

Sort the array using an efficient sorting algorithm like `std::sort`, which takes $O(n \cdot logn)$ time. Then return the element at index `k-1` as the $k^{\text{th}}$ largest element

| Metric | Complexity        |
| ------ | ----------------- |
| Time   | $O(n \cdot logn)$ |
| Space  | $O(1)$            |

## Using Heap

We maintain a heap (`priority_queue` in C++) of size at most $k$ as we scan `nums[]`. Once the heap exceeds size of $k$ elements, we **pop** its top element so only $k$ elements remain.

> A heap only lets you inspect and pop its **top** i.e highest-priority element (minimum in a min-heap, maximum in a max-heap), and never any other arbitrary element below it

### Using Max-Heap

If you push elements into a **max-heap** and pop whenever its size exceeds $k$, you are **repeatedly discarding the largest** element among the $k + 1$ values seen. That **keeps** the $k$ **smallest** elements seen so far, with the largest of those small values at top and NOT the $k^{\text{th}}$ largest, which is we need instead

> The task of finding $k^{\text{th}}$ **largest** element in array of size $n$ also means finding the $(n-k+1)^{\text{th}}$ **smallest** element in the array

To make a max-heap work, you would have to do either of these two approaches:

Option 1) Maintain max-heap heap of size $(n-k+1)$ to track and return the $(n - k + 1)^{\text{th}}$ smallest at the top as answer. If let $m=(n-k+1)$, this takes $O(n \cdot logm)$ time and $O(m)$ space

Option 2) Push ALL the $n$ elements of array into max-heap and then pop from it $(k-1)$ times. Return remaining top of heap as answer. Assuming you use `make_heap()` to build heap from entire array, this approach takes time of $O(n + k\cdot logn)$ and $O(n)$ space

### Using Min-Heap (recommended)

Maintaining a min-heap of size $k$ as we process through array elements stores only the $k$ **largest** elements encountered so far. Its **top** element is the **minimum** among those $k$ **largest** values, which is is the exact threshold separating the top $k$ from everything smaller, and leads to the $k^{\text{th}}$ largest element at top of min-heap once all elements are processed.

```cpp title="Using Min-Heap"
// Min-Heap template alias
template <typename T>
using min_heap = priority_queue<T, vector<T>, greater<T>>;

int findKthLargest (const vector<int> &nums, const int k) {
    min_heap<int> minHp;
    for (const int &curr : nums) {
        minHp.push(curr);        // Push current element into min-heap
        if (minHp.size() > k) {  // Whenever heap size exceeds k
            minHp.pop();         // Pop element at top of heap (lowest among existing values in heap)
        }
    }
    // After all elements are processed, we'll have "k" largest elements in min-heap
    // and the element at the top of heap is the kth largest i.e. our answer
    return minHp.top();
}
```

Since each of the $n$ elements does at most **one push and pop** operation on a heap of size at most $k$ elements, the time complexity is $O(n \cdot logk)$ and space complexity is $O(k)$

| Metric | Complexity        |
| ------ | ----------------- |
| Time   | $O(n \cdot logk)$ |
| Space  | $O(k)$            |

## Quick-Select

As we had seen in the [Quick-Select algorithm](/code-journal/dsa/dsa/sorting-searching/05-quick-sort#quick-select), we repeatedly pick a pivot and `partition()` the working array until we have reached a partitioned-pivot index of `k-1`

The working array gets reduced at each step as we're running `partition()` function on the part that contains the `k-1` index. Quick-Select has worst-case running time of $O(n^2)$ when we have unbalanced partitioning and working subarray one reduces by one at each time. However, we find that on average, it has a much better running time of $O(2n)$

Note that Quick-Select **modifies the input array** during the partitioning step

```cpp title="Quick Select"
int partition (const int low, const int high, vector<int> &arr) {
    /* same as used in Quick-Sort */
}

// Function to find k-th LARGEST element from an Unsorted array
int quickSelect (vector<int> &arr, const int k) {
    const int n = arr.size();
    if (k < 1 || k > n) return INT_MIN;  // Invalid 'k' value

    // Set index of k-th largest element in sorted array (0-indexed) to look for
    const int targetIdx = (n - k);

    int low = 0, high = n - 1;  // initially working subarray is entire input array
    while (low <= high) {       // Continue till working subarray isn't empty
        // Partition current working subarray around pivot chosen from it
        int partitionIdx = partition(low, high, arr);
        // Compare partitionIdx with required targetIdx
        if (targetIdx == partitionIdx) {  // Target index same as currently partitioned pivot
            return arr[partitionIdx];     // return element at this index as k-th largest
        }
        if (targetIdx < partitionIdx) {  // Target index lies in part to LEFT of pivot
            high = partitionIdx - 1;     // Shrink working subarray to LEFT part BEFORE pivot
        } else {                         // Target index lies in part to RIGHT of pivot
            low = partitionIdx + 1;      // Shrink working subarray to RIGHT part AFTER pivot
        }
    }
    return INT_MIN;  // Unreachable when provided 'k' is valid
}
```

| Metric | Complexity                                  |
| ------ | ------------------------------------------- |
| Time   | $O(n)$ on avg but in $O(n^2)$ in worst-case |
| Space  | $O(1)$                                      |

## Counting-Sort

When the element values lie within a known, **bounded range** as `[minVal, maxVal]` of reasonable size, we can **count occurrences** of each value in a frequency array and **walk downward** from `maxVal` to `minVal`, **subtracting frequencies** from `remaining` (initialized to $k$) until `remaining` reaches `0` or less

```cpp title="Counting Sort"
int findKthLargest (const vector<int> &nums, const int k) {
    // Find minimum and maximum value in array
    const auto &[minValPtr, maxValPtr] = minmax_element(nums.begin(), nums.end());
    int minVal = *minValPtr, maxVal = *maxValPtr;
    // Find range of values present within the array
    int range = (maxVal - minVal) + 1;
    // Initialize frequency map to accommodate values for keys [0, range)
    vector<int> freq(range, 0);  // Initially all have frequency zero
    // Build the frequency map
    for (const int &elem : nums) {
        freq[elem - minVal]++;  // key is "elem-minVal" and value is frequency of "elem"
    }
    // Start traversing frequency map backwards from "maxVal" till "k" number of elements covered
    int remaining = k;
    for (int val = maxVal; val >= minVal; val--) {
        remaining -= freq[val - minVal];  // Decrement by as many as that value's frequency
        if (remaining <= 0) {             // When no more remaining (already decremented for k-th largest)
            return val;                   // STOP and return that value as k-th largest element
        }
    }
    return INT_MIN;  // When freq[] exhausted before "k" (not applicable for valid "k")
}
```

Let $R$ be the range of values present in the array i.e. `(maxVal - minVal) + 1` which is also the size of frequency map array `freq[]`

- We make two passes of entire array, first to find the maximum-minimum values and then for building our frequency build, which takes $O(2n)$ time
- Then, for returning the $k^{\text{th}}$ largest element, we are traversing the `freq[]` array backwards till $k$ count of elements have been covered. In worst case, we might end up covering the entire `freq[]` array, which means $O(R)$ worst-case time for this step

| Metric | Complexity          |
| ------ | ------------------- |
| Time   | $O(2n + R)$         |
| Space  | $O(R)$ for `freq[]` |

> As we can see, this Counting-Sort approach works well when the **range of values $R$ is comparable or preferably smaller than $n$** and even when array contains lot of **duplicate elements**.

Unlike Quick-Select, this approach does not modify the given input array which might be desired in certain question requirements
