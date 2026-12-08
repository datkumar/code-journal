---
title: Primes till N (Sieve of Eratosthenes)
ds: [array]
techniques: [special-algo, math]
level: 2
links:
  [
    https://www.geeksforgeeks.org/problems/sieve-of-eratosthenes5242/1,
    https://leetcode.com/problems/count-primes/description/,
  ]
---

**Contents**:

- [Problem Statement](#problem-statement)
- [Checking Primality](#checking-primality)
  - [Brute-force Primality Check](#brute-force-primality-check)
  - [Optimized Primality Check](#optimized-primality-check)
- [Brute-force approach](#brute-force-approach)
- [Sieve of Eratosthenes algorithm](#sieve-of-eratosthenes-algorithm)
  - [Some optimizations on Sieve](#some-optimizations-on-sieve)

## Problem Statement

Given a number $N$, our task is to print all primes less than or equal to $N$

```txt title="Example"
Input: N = 35
Output: [2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31]
```

---

## Checking Primality

Before finding primes till $n$, we should first know how to test if any given number is prime or not. Note that $1$ is neither prime nor composite. A prime number has only two factors: $1$ and the number itself

### Brute-force Primality Check

To find if any given number $n$ is prime, the brute force approach would be to loop till $n-1$ (we are excluding checking $1$ and $n$ itself) to see if we find any number that divides $n$, in which case the number is NOT prime. This brute-force loop takes $O(n)$ time as we are checking all numbers from $2$ to $n-1$ if they divide $n$

```cpp
bool isPrime (const int n) {
    for (int i = 2; i <= (n - 1); i++) {
        if (n % i == 0) return false;
    }
    return true;
}
```

### Optimized Primality Check

We might naively think to make the loop go till $n/2$, which would _still_ be $O(n)$ time-complexity. However, we can observe a repeating pattern that can help us limit the bounds for the loop

Consider a number $n=60$. Start writing the factor-divisor pairs of $n$:

```txt
1 x 60
2 x 30
3 x 20
4 x 15
5 x 12
6 x 10
-------
10 x 6
12 x 5
15 x 4
20 x 3
30 x 2
60 x 1
```

All the pairs after the line are the same as the previous ones, just being **flipped**. That means, while checking each number which happens to be a factor, we find the divisor also as another factor of $n$. We have to find the point where that line should be placed after which the flip happens so that our loop only iterates till the line

Let ${a,b}$ denote our pairs. All the pairs before the line have $(a < b)$ and all the pairs after the line have $(a > b)$. It might also happen that $(a = b)$ if the number is a perfect square like for $n=36$ shown below:

```txt
1 x 36
2 x 18
3 x 12
4 x 9
6 x 6
-------
9 x 4
12 x 3
18 x 2
36 x 1
```

> We can say that we should only continue our loop till **square-root** of $n$ such as till $6$ when $n=36$

Also, we are ignoring the first and last pairs as they are $1$ and the number $n$ itself. The time complexity of this optimized primality check would be $O(\sqrt n)$

Rather than writing `i < sqrt(n)` as the loop's bounding condition in our code (which would take $O(\log n)$ to calculate each time), we instead write `(i*i) <= n`. Also, the value of `i*i` might overflow for large input `n`, so we either cast it to `long long` as `(1LL * i*i) <= n` or divide `n` as `i <= (n/i)`. The the main win of using `i * i <= n` is avoiding floating-point precision issues.

```cpp
bool isPrime (const int n) {
    for (int i = 2; i * i <= n; i++) {
        if (n % i == 0) return false;
    }
    return true;
}
```

---

## Brute-force approach

The brute-force way to find all primes till given $N$ would be to run our prior optimized `isPrime()` primality-check function for each of the numbers from $2$ to $N$

```cpp
vector<int> primesTillN (const int N) {
    vector<int> primes;
    for (int i = 2; i <= N; i++) {
        if (isPrime(i)) {
            primes.emplace_back(i);
        }
    }
    return primes;
}
```

The overall time-complexity $T(N)$ as function of given input number $N$ is:

$$
T(N) = \sqrt{2} + \sqrt{3} + ... + \sqrt{N} = O \Bigl( \sum_{i=2}^{N} \sqrt{i} \Bigr)
$$

Using integration as approximation of summation:

$$
\sum_{i=2}^{N}\sqrt{i} \space \approx \space \int_2^N \sqrt{x}\,dx
$$

Evaluating the definite integral, we get:

$$
T(N) \space = \space \left[\frac{x^{3/2}}{3/2}\right]_2^N  \space = \space \frac{2}{3}(N^{3/2} - 2\sqrt2 )
$$

$$
\therefore \boxed{
    T(N) = O(N^{3/2}) =  O(N \cdot \sqrt N)
}
$$

| Metric | Complexity                                                                  |
| ------ | --------------------------------------------------------------------------- |
| Time   | $O(N \cdot \sqrt N)$                                                        |
| Space  | $O(1)$ ... no extra space (ignoring space for storing answer in `primes[]`) |

---

## Sieve of Eratosthenes algorithm

- We create a boolean array `sieve[]` of $N+1$ elements (0-indexed) and **initially mark all as prime** i.e. having value `true`
- Just like a sieve, at each pass, we would be filtering out the **multiples** of the currently picked number and marking them as NOT prime i.e. set their value to `false`
- Any arbitrary number $k$ that was NOT set to `false` (i.e. not marked composite) by any of the previous $(k-1)$ numbers, can be concluded to be a **prime** number
- If current number had already been marked as composite previously i.e. having value `false`, we do NOT process it i.e. we skip marking its multiples. All of its multiples are already multiples of its prime factors, which were handled by previous passes

**Note**: The multiples to be marked should start by multiplying `curr` with `times` starting at $2$ and NOT $1$, as we don't want to the number itself to be marked composite

```cpp title="Naive Sieve"
vector<int> primesTillN (int N) {
    // Stores which numbers have been marked prime/composite
    vector<uint8_t> sieve(N + 1, 1);  // Initially all marked as prime i.e '1' value
    sieve[0] = sieve[1] = 0;          // 0,1 NOT prime so '0' value
    for (int curr = 2; curr <= N; curr++) {
        if (sieve[curr] == 1) {  // NOT marked Composite by previous elements
            // Mark factors of 'curr' as Composite i.e. '0' value
            for (int times = 2; curr * times <= N; times++) {
                sieve[curr * times] = 0;
            }
        }
    }
    // Retrieve all primes from sieve[] to build final answer
    vector<int> primes;
    for (int i = 2; i <= N; i++) {
        if (sieve[i] == 1) primes.emplace_back(i);
    }
    return primes;
}
```

- The value of `curr * times` might overflow for large input `N`, so we should cast it to `long long` as `1LL * curr * times`
- Instead of `vector<uint8_t> sieve(N + 1, 1)` and setting values as `0` (Composite) or `1` (Prime), we could also initialize a `bitset<5000001>` assuming max-constraints for $N$ as $5 \cdot 10^6$ and set/unset the **bit** at the respective number's index

Analyzing the **time-complexity** of this sieve method:

- The outer `for` loop runs for `curr` from $2$ to $N$ so at most $N$ iterations
- The inner loop only executes when `curr` is prime (i.e. marked `1`). For a prime $p$, it marks its multiples starting from $2p$ taking roughly $(N/p)$ steps before it exceeds $N$
- The total steps summing over all primes $p \leq N$ becomes as shown below

$$
\sum_{p \le N} \frac{N}{p} \approx N \sum_{p \le N} \frac{1}{p}
$$

By [Mertens' second theorem](https://en.wikipedia.org/wiki/Mertens'_theorems#Second_theorem), in the asymptotic limit as $N \rightarrow \infin$, the sum of reciprocals of primes upto $N$ becomes:

$$
\sum_{p \le N} \frac{1}{p} = \log \log (N) + M + o(1)
$$

where $M \approx 0.2615$, is the Meissel-Mertens constant and $\log\log(N)$ means $\log(\log(N))$

$$
\therefore \space T(N) =  N \sum_{p \le N} \frac{1}{p} = N \Bigl( \log \log (N) + O(1) \Bigr) \implies O(N \cdot \log \log (N))
$$

- The final loop to build answer from `sieve[]` takes $O(N)$ time, which is overpowered by the previous $O(n\log\log n)$ term

| Metric | Complexity                                                                 |
| ------ | -------------------------------------------------------------------------- |
| Time   | $O(N \cdot \log \log (N))$                                                 |
| Space  | $O(N)$ ... for `sieve[]` (ignoring space for storing answer in `primes[]`) |

Also refer [Terence Tao's blog entry about Merten's theorems](https://terrytao.wordpress.com/2013/12/11/mertens-theorems/)

### Some optimizations on Sieve

```txt
2: 4, 6, 8, 10, 12, 14, ...
3: 6, 9, 12, 15, 18, 21, ...
4: SKIP
5: 10, 15, 20, 25, 30, 35, ...
6: SKIP
7: 14, 21, 28, 35, 42, 49, ...
```

- Note that for any arbitrary prime $k$ during the passes for which we are marking its multiples as composite:

  $2\cdot k$ would already have been marked as composite during pass of $2$

  $3\cdot k$ would already have been marked as composite during pass of $3$ and so on

  $(k-1) \cdot k$ would also have been marked as composite during pass of $(k-1)$

  Thereby, when starting the pass of arbitrary $k$, we should start marking multiples from $k\cdot k$ onwards, making the inner `for` loop as:

  ```cpp
  for (int times = curr; curr * times <= N; times++) {
      sieve[curr * times] = 0;
  }
  ```

- Since the inner loop is starting from `curr * curr`, the outer loop should only go till $\sqrt N$ i.e. only until `(curr * curr <= N)`

The final optimized sieve code would become:

```cpp title="Optimized Sieve"
vector<int> sieve (int N) {
    vector<uint8_t> sieve(N + 1, 1);
    sieve[0] = sieve[1] = 0;
    // "curr" going till just sqrt(N)
    for (int curr = 2; (1LL * curr * curr) <= N; curr++) {
        if (sieve[curr] == 1) {
            // Marking the multiples composite starting from (curr * curr) onwards
            for (int times = curr; (1LL * curr * times) <= N; times++) {
                sieve[curr * times] = 0;
            }
        }
    }
    vector<int> primes;
    for (int i = 2; i <= N; i++) {
        if (sieve[i] == 1) primes.emplace_back(i);
    }
    return primes;
}
```

Even though we've decreased a lot of the redundant work, the overall time complexity is still asymptotically $O(N \cdot \log \log (N))$

To reach true $O(N)$ time, a linear sieve marks each composite number _once_ using its _smallest_ prime factor. In practice, this optimized Sieve is fast and simple for typical constraints such as $N \le 10^7$, whereas very large $N$ is constrained by memory and cache behavior, where a **Segmented Sieve** is often preferred for range queries or tight memory limits.

**Further reading**:

- [Sieve of Eratosthenes - CP Algorithms](https://cp-algorithms.com/algebra/sieve-of-eratosthenes.html#find-primes-in-range). It also covers Segmented Sieve to finding primes within a range
- [Linear Sieve - CP Algorithms](https://cp-algorithms.com/algebra/prime-sieve-linear.html)
