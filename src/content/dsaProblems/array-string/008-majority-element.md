---
title: Majority Element (Moore's Voting)
ds: [array]
techniques: [math, special-algo]
level: 1
links:
  [
    https://leetcode.com/problems/majority-element/,
    https://www.geeksforgeeks.org/problems/majority-element-1587115620/1,
  ]
---

## Problem Statement

Given an array `nums[]` of size `n`, return the majority element.

The **majority element** is the element that appears **more than** $\Bigl\lfloor \dfrac{n}{2} \Bigr\rfloor$ times. You may assume that the majority element **always exists** in the array.

Constraints: $1 \leq n \leq 5 \cdot 10^4$

```txt title="Examples"
Input: nums = [3,2,3]
Output: 3

Input: nums = [2,2,1,1,1,2,2]
Output: 2
```

## Frequency Count and Updating max-freq element

We maintain a hashmap `freq` storing key-value pairs as `{number: frequency}` to calculate frequency-count of each element in the array. In the same pass that we are calculating the majority element, we also keep updating the **max-frequency element** as we're iterating over all the elements

```cpp title="Frequency Count and updating max-freq element"
int majorityElement (const vector<int> &nums) {
    // Hashmap to store frequency count
    unordered_map<int, int> freq;
    // Initially just the first element is taken and assumed as majority element
    int majorityElem = nums.front();
    freq[nums.front()] = 1;
    // Iterate through rest of array elements
    for (int i = 1; i < nums.size(); i++) {
        int curr = nums[i];
        // Update frequency of current value
        if (!freq.count(curr)) {  // First-time encountered this value
            freq[curr] = 1;
        } else {
            freq[curr]++;
        }
        // Update Majority Element when a higher frequency count is encountered
        if (freq[curr] > freq[majorityElem]) {
            majorityElem = curr;
        }
    }
    return majorityElem;
}
```

The hashmap stores as many keys as the number of **unique** elements present in the array. Since we know the majority element occurs at least $\Bigl\lfloor \dfrac{n}{2} \Bigr\rfloor$ times, the total number of keys stored would become at most:

$n - \Bigl\lfloor \dfrac{n}{2} \Bigr\rfloor \approx \dfrac{n}{2} \implies O(n)$

| Metric | Complexity                      |
| ------ | ------------------------------- |
| Time   | $O(n)$ ... single pass of array |
| Space  | $O(n)$                          |

## Moore's Voting algorithm

The [Boyer–Moore majority vote algorithm](https://en.wikipedia.org/wiki/Boyer%E2%80%93Moore_majority_vote_algorithm) is based on the intuition that the **majority element can survive decrements by other non-majority elements** as it has frequency count **greater** than $\Bigl\lfloor \dfrac{n}{2} \Bigr\rfloor$

![Moore's Voting algorithm illustration](https://upload.wikimedia.org/wikipedia/commons/c/c7/Boyer-Moore_MJRTY.svg?utm_source=en.wikipedia.org&utm_campaign=index&utm_content=original)

```cpp title="Moore's Voting algorithm"
int majorityElement (const vector<int> &nums) {
    // Initially first element is taken as candidate having one vote
    int candidate = nums.front();
    int netVote = 1;
    // Iterate through rest of array elements
    for (int i = 1; i < nums.size(); i++) {
        int curr = nums[i];
        if (curr == candidate) {  // Current element SAME as candidate
            netVote++;            // Increment vote of candidate
        } else {                  // Current element NOT SAME as candidate
            netVote--;            // Decrement vote of candidate
            // When netVote below 1, REPLACE that candidate with current element
            if (netVote < 1) {
                candidate = curr;
                netVote = 1;
            }
        }
    }
    return candidate;
}
```

We could also have intialized `candidate` to some arbitrary value `INT_MIN` that does NOT occur in array, `netVote` to zero and iterate through array elements as `for(int curr: nums)`

| Metric | Complexity |
| ------ | ---------- |
| Time   | $O(n)$     |
| Space  | $O(1)$     |

## What if Majority element does NOT exist?

In given question, it was guaranteed that the valid majority element having frequency greater than $\Bigl\lfloor \dfrac{n}{2} \Bigr\rfloor$ EXISTS in the array. But what would happen if such element did NOT exist?

- Our first frequency count approach would find some mode having either the highest frequency or the last-seen element having the highest frequency in a multi-modal input array (multiple values having the same max frequency).
- Moore's algorithm only guarantees that IF a valid majority element _exists_, it will survive to become the **final** `candidate` value. If no such element exists, `candidate` is just the **most recent survivor** out of the cancellations.

> We would need **another pass of the array to verify** that the final element we got is ACTUALLY the majority element, i.e. check that its frequency count is more than $\Bigl\lfloor \dfrac{n}{2} \Bigr\rfloor$

If the candidate's frequency count in the array is NOT greater than $\Bigl\lfloor \dfrac{n}{2} \Bigr\rfloor$, then it is NOT the majority element and we should return a relevant **NOT-FOUND value** such as `-1` or `INT_MIN` as described by the question to be our final answer

```cpp
int majorityElement (const vector<int> &nums) {
    const int n = nums.size();
    int candidate = nums.front();
    int netVote = 1;
    for (int i = 1; i < n; i++) {
        int curr = nums[i];
        if (curr == candidate) {
            netVote++;
        } else {
            netVote--;
            if (netVote < 1) {
                candidate = curr;
                netVote = 1;
            }
        }
    }
    // Verify that our candidate's frequency count is actually greater than floor(n/2)
    int cnt = 0;
    for (const int &val : nums) {
        if (val == candidate) cnt++;
    }
    if (cnt > n / 2) return candidate;
    return -1;
}
```

Since we're making **two passes** of the array, the time complexity becomes $O(2n)$
