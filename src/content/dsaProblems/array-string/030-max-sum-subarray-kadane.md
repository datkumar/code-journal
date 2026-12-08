---
title: Max-Sum Subarray (Kadane)
ds: [array]
techniques: [special-algo]
level: 2
links:
  [
    https://leetcode.com/problems/maximum-subarray,
    https://www.codechef.com/practice/course/arrays-strings-advanced/ARRAYSP06/problems/PRINTSUBARAY,
  ]
---

## Problem Statement

Given an integer array `nums[]`, find the **subarray** having the **largest sum**

- A subarray is a **contiguous** segment of elements taken from `nums[]`.
- An **empty subarray** (having sum zero) is a valid subarray to be considered, such as when **all elements are negative** in the array

The linked problems ask for the maximum sum of a non-empty subarray; this generalized version returns the subarray itself and can be simplified by dropping the index tracking and returning `maxSum` (or the least negative element if non-empty subarray is required)

```txt title="Examples"
Input: nums = [-2,1,-3,4,-1,2,1,-5,4]
Output: [4,-1,2,1]
Explanation: The contiguous subarray [4,-1,2,1] has the largest sum 6.

Input: nums = [1]
Output: [1]
Explanation: The subarray [1] has the largest sum 1.

Input: nums = [-2, -5, 6, -2, -3, 1, 5, -6]
Output: [6, -2, -3, 1, 5]
Explanation: The contiguous subarray [6, -2, -3, 1, 5] has the largest sum 7.

Input: nums = [-4, -2, -7]
Output: []
Explanation: All elements are negative, so returning an empty subarray gives sum 0.
```

## Brute-force

We generate all subarrays and find sum of each. We keep updating the max-sum subarray whenever a higher sum subarray is encountered

Check every contiguous subarray `nums[L..R]`, compute its sum, and record the bounds `[ansStartIdx, ansEndIdx]` whenever a larger sum is found

```txt
For each start index L from 0 to n - 1:
  For each end index R from L to n - 1:
    Compute sum of elements from index L to R
    If sum > maxSum:
      Update maxSum and record L, R into ansStartIdx, ansEndIdx

If maxSum < 0: Return empty subarray
Else: Return elements of subarray [ansStartIdx, ansEndIdx] inclusive
```

<details>
<summary><strong>C++ Implementation Code</strong></summary>

```cpp title="Brute-force"
vector<int> maxSumSubarray (const vector<int> &nums) {
    int maxSum = INT_MIN, ansStartIdx = -1, ansEndIdx = -1;
    // Iterate over each array element
    for (int L = 0; L < nums.size(); L++) {
        // Start forming subarray starting from current element and adding one element at a time
        for (int R = L; R < nums.size(); R++) {
            // Calculate sum of current subarray i.e. nums[L...R]
            int currSum = 0;
            for (int i = L; i <= R; i++) {
                currSum += nums[i];
            }
            // When current subarray's sum is greater than existing max-sum subarray
            if (currSum > maxSum) {
                // Update max-sum subarray to be the current subarray
                maxSum = currSum, ansStartIdx = L, ansEndIdx = R;
            }
        }
    }
    // When negative max-sum subarray, return empty subarray as answer
    if (maxSum < 0) return {};
    // Else return the max-sum subarray nums[ansStartIdx...ansEndIdx] as answer
    return vector<int>(nums.begin() + ansStartIdx, nums.begin() + ansEndIdx + 1);
}
```

</details>

The overall time complexity is given by the total number of inner addition steps, which can be expressed as a sum:

$$
T(n) = \sum_{L=0}^{n-1} \sum_{R=L}^{n-1} (R - L + 1)
$$

<details>
<summary><strong>Expand this to know we arrive at the summation answer</strong></summary>

**Step 1**: Fix $L$ and sum over $R$:

Let $k = (R - L)$

As $R$ goes from $L$ to $(n - 1)$, $k$ goes from $0$ to $(n - 1 - L)$

The inner sum becomes the sum of the first $(n - L)$ natural numbers:

$$
\sum_{k=0}^{n-L-1} (k + 1) = 1 + 2 + \dots + (n - L) = \frac{(n - L)(n - L + 1)}{2}
$$

**Step 2**: Sum over $L$ from $0$ to $(n - 1)$:

Let $j = (n - L)$

As $L$ goes from $0$ to $(n - 1)$, $j$ goes from $n$ down to $1$:

$$
\sum_{j=n}^{1} \frac{j(j + 1)}{2} = \sum_{j=1}^{n} \frac{j(j + 1)}{2} = \frac{1}{2} \sum_{j=1}^{n} (j^2 + j)
$$

**Step 3**: Apply standard series formulas:

We know,

$$
\sum_{j=1}^{n} j^2 = \frac{n(n+1)(2n+1)}{6}
\quad\text{and}\quad
\sum_{j=1}^{n} j = \frac{n(n+1)}{2}
$$

Substituting the evaluated values of the two expressions, we get:

$$
T(n) = \frac{1}{2} \left[ \frac{n(n+1)(2n+1)}{6} + \frac{n(n+1)}{2} \right]
$$

After simplifying, we get:

$$
T(n) = \frac{n(n+1)(n+2)}{6}
$$

Since we consider the dominant term's power in asymptotic notation, the time complexity is $O(n^3)$

</details>

- After solving the summation, we get that there are around $\frac{n(n+1)(n+2)}{6}$ element additions across all `nums[L..R]` subarrays, making the time complexity as $O(n^3)$
- We are ignoring the space required for storing the answer subarray itself, which could be $O(n)$ at worst when the entire `nums[]` is the answer subarray

| Metric | Complexity |
| ------ | ---------- |
| Time   | $O(n^3)$   |
| Space  | $O(1)$     |

## Sliding Window of Dynamic size

Instead of manually calculating the current subarray's sum each time an element is added to an existing subarray, we maintain a sliding window and add to sum the value at incremented `R`. The sum resets to zero when one `L` index's pass is done and next incremented `L` index's pass starts

<details>
<summary><strong>C++ Implementation Code</strong></summary>

```cpp title="Sliding Window of Dynamic size"
vector<int> maxSumSubarray (const vector<int> &nums) {
    int maxSum = INT_MIN, ansStartIdx = -1, ansEndIdx = -1;
    for (int L = 0; L < nums.size(); L++) {
        // Reset window as empty subarray with sum zero when starting pass for new "L"
        int currSum = 0;
        for (int R = L; R < nums.size(); R++) {
            // Add current "R" index element's value to sum of the window
            currSum += nums[R];
            // Update max-sum subarray if current subarray's sum is greater than it
            if (currSum > maxSum) {
                maxSum = currSum, ansStartIdx = L, ansEndIdx = R;
            }
        }
    }
    if (maxSum < 0) return {};
    return vector<int>(nums.begin() + ansStartIdx, nums.begin() + ansEndIdx + 1);
}
```

</details>

Using a sliding window of dynamic size has reduced the work of finding subarray sum to $O(1)$ as we're just incrementing by one element at updated `R` index. The resulting time complexity equals the number of subarrays being formed, which is:

$$
T(n) = n + (n-1) + ... + 2 + 1 = \dfrac{n(n+1)}{2} \implies O(n^2)
$$

| Metric | Complexity |
| ------ | ---------- |
| Time   | $O(n^2)$   |
| Space  | $O(1)$     |

## Kadane's algorithm

[Kadane's algorithm](https://en.wikipedia.org/wiki/Maximum_subarray_problem#Kadane's_algorithm) builds on the idea that if an ongoing subarray's running sum i.e. `currSum` becomes **negative**, keeping it only hurts any subarray extended further to the right. **Dropping** the ongoing subarray and starting a new subarray with `currSum = 0` gives a better subarray sum than carrying a negative prefix forward.

Note that we are dropping the subarray when sum of entire subarray becomes negative, and not dropping just because we encounter a negative element

![Kadane's algorithm choice intuition](/code-journal/diagrams/kadane.svg)

As `R` advances through `nums[]`, we add `nums[R]` to `currSum` and check two things:

- If `currSum > maxSum`, record `maxSum` and the current bounds `L, R` in `ansStartIdx, ansEndIdx`
- If `currSum < 0`, discard the current window by setting `currSum = 0` and moving the window-start pointer as `L = R + 1`

```cpp title="Kadane's algorithm"
vector<int> maxSumSubarray (const vector<int> &nums) {
    int maxSum = INT_MIN, ansStartIdx = -1, ansEndIdx = -1;
    // Start both window pointers at index 0 with an empty running sum
    int L = 0, R = 0, currSum = 0;
    // Scan through the array ONCE with window-end pointer R
    while (R < nums.size()) {
        // Include nums[R] in the current candidate subarray so add its value to currSum
        currSum += nums[R];
        // Record new best subarray if current subarray's sum beats maxSum
        if (currSum > maxSum) {
            maxSum = currSum;
            ansStartIdx = L, ansEndIdx = R;
        }
        // If current subarray's sum has become negative, DROP that subarray
        if (currSum < 0) {
            currSum = 0;  // as current subarray discarded, reset running sum to 0
            L = R + 1;    // start next subarray from index (R+1) as window-start
        }
        R++;  // Advance window-end pointer ahead to inspect the next element
    }
    // When negative max-sum subarray, return empty subarray as answer
    if (maxSum < 0) return {};
    // Else return the max-sum subarray nums[ansStartIdx...ansEndIdx] as answer
    return vector<int>(nums.begin() + ansStartIdx, nums.begin() + ansEndIdx + 1);
}
```

Since `R` advances through the array visiting each element only once (and updating `L` as needed when resetting window), the overall running time complexity becomes $O(n)$

| Metric | Complexity |
| ------ | ---------- |
| Time   | $O(n)$     |
| Space  | $O(1)$     |
