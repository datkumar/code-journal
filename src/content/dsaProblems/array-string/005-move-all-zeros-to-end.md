---
title: Move all Zeros to end of array
ds: [array]
techniques: [2-ptr]
level: 1
links: [https://leetcode.com/problems/move-zeroes/]
---

## Problem Statement

Given an array of integers `arr[]`, move all the `0`s to the end of the array while maintaining the relative order of all non-zero elements

```txt title="Examples"
Input: arr[] = [1, 2, 0, 4, 3, 0, 5, 0]
Output: [1, 2, 4, 3, 5, 0, 0, 0]

Input: arr[] = [0]
Output: [0]
```

## Using Temporary array

We store non-zero elements in new temporary array. Then set original array's elements as per the temporary array's contents, and set all remaining places as all zeros

<details>
<summary><strong>C++ Implementation Code</strong></summary>

```cpp title="Using Temporary array"
void pushZerosToEnd (vector<int> &arr) {
    // Store non-zero elements temporary array as per their original order
    vector<int> temp;
    for (const int &x : arr) {
        if (x != 0) temp.emplace_back(x);
    }
    // Set non-zero elements in original array as per original order
    for (int i = 0; i < temp.size(); i++) {
        arr[i] = temp[i];
    }
    // Set remaining elements in original array as zeros
    for (int i = temp.size(); i < arr.size(); i++) {
        arr[i] = 0;
    }
}
```

</details>

Let the array contain $x$ non-zero elements, which in worst case would be same as size of array $n$

**Total time**: $O(n) + O(x) + O(n-x) \implies O(2n)$

We are using $O(x)$ extra space to store the temporary array, which at worst could be $O(n)$

| Metric | Complexity |
| ------ | ---------- |
| Time   | $O(2n)$    |
| Space  | $O(n)$     |

## Pack non-zero elements and Counting

The problem asks to move all zeros to the end, which in other words means to

> **Pack all non-zero elements at the start** while maintaining their relative order and then have all zeros after it

- We move through the array keeping track of how many non-zero elements we've seen (and packed at start) so far in the `count` variable. So we have elements from index `0` to `count-1` as the packed non-zero ones from before
- When we encounter a new non-zero element, it should be placed after the existing packed non-zero elements i.e. at index `count`. After placing it next to previous packed elements, we increment `count` as the number of packed elements also increased by one.
- When we are done with our first pass and packed all the non-zero elements of the array at the start and knowing their `count` value, we set all the remaining `(n-count)` elements as zeros to get our desired final result state

```cpp title="Packing non-zero elements and Counting"
void pushZerosToEnd (vector<int> &arr) {
    int count = 0;                 // Tracks how many non-zero elements we've seen
    for (const int &elem : arr) {  // Move through array's elements
        if (elem != 0) {           // Whenever non-zero element encountered,
            arr[count] = elem;     // Append it next to existing non-zero elements
            count++;               // Increment count of non-zero elements
        }
    }
    // Set the last (n-count) elements as all zeros
    for (int i = count; i < arr.size(); i++) {
        arr[i] = 0;
    }
}
```

<details>
<summary>Here is another way to write similar approach code</summary>

```cpp
void pushZerosToEnd (vector<int> &arr) {
    int count = 0;
    for (int i = 0; i < arr.size(); i++) {
        if (arr[i] != 0) {
            arr[count++] = arr[i];
        }
    }
    while (count < arr.size()) {
        arr[count++] = 0;
    }
}
```

</details>

If the array of size $n$ contains $x$ non-zero elements, the first pass would take $O(n)$ time after which we'd have the first $x$ packed non-zero elements. Then, we'd set the remaining $n-x$ elements as all zeros in second pass

**Total time** = $O(n) + O(n-x) \implies O(2n -x)$

| Metric | Complexity  |
| ------ | ----------- |
| Time   | $O(2n - x)$ |
| Space  | $O(1)$      |

## Two-pointers and Swapping

Here also, we'll be packing the non-zero elements at start, but we'll use swapping to place the new non-zero element after existing packed non-zero elements. We maintain two pointers `L` and `R`.

- The `R` pointer tracks current element as we're iterating through elements of the array
- The `L` pointer tracks where the new upcoming non-zero entry should be placed. If no zero element was encountered before, both `L` and `R` are pointing to the same element

Upon encountering a new non-zero element, swap it with `L` to append it after existing packed non-zero elements. Also increment `L` as we've added a new entry into the packed non-zero elements

```cpp
void pushZerosToEnd (vector<int> &arr) {
    const int n = arr.size();
    int L = 0, R = 0;
    while (R < n) {
        if (arr[R] != 0) {
            swap(arr[R], arr[L]);
            L++;
        }
        R++;
    }
}
```

Since `R` is moving across the array elements only once and swapping its value with `L` at any step where needed, we're going through just one pass of array, so $O(n)$ time

| Metric | Complexity |
| ------ | ---------- |
| Time   | $O(n)$     |
| Space  | $O(1)$     |
