# Q2. Split Array Largest Sum

**LeetCode:** [410. Split Array Largest Sum](https://leetcode.com/problems/split-array-largest-sum/)  
**Topics:** Array, Binary Search, Dynamic Programming, Greedy, Prefix Sum  
**Difficulty:** Hard

---

## Problem

Given an integer array `nums` and an integer `k`, split `nums` into exactly `k` non-empty contiguous subarrays.

Return the minimum possible value of the largest sum among these `k) subarrays.

### Example

**Input**
```text
nums = [7, 2, 5, 10, 8]
k = 3
```

**Output**
```text
14
```

One optimal partition is:

```text
[7, 2, 5] | [10] | [8]
    14        10     8
```

The largest subarray sum is `14`, and no other valid partition gives a smaller largest sum.

---

## Approach 1: Brute Force Recursion

### Idea

Try every valid position where the current subarray can end.

Track:
- `start`: starting index of the current subarray.
- `parts`: number of subarrays still to create.
- `currentMax`: largest sum among the subarrays already selected.
- `subarraySum`: sum of the current subarray.

When only one part remains, all remaining elements must belong to that final subarray.

### Step-by-step implementation

1. Start recursion at index `0` with `k` parts remaining and `currentMax = 0`.
2. If only one part remains, sum all elements from `start` to the end. This suffix must be the final subarray.
3. Update the largest subarray sum using `Math.max(currentMax, lastSum)`.
4. Update the global minimum answer using `Math.min(min, max)`.
5. Otherwise, grow the current subarray one element at a time using `end`.
6. For each possible end, update `subarraySum` and the largest sum so far.
7. Recurse from `end + 1` with one fewer part.
8. Stop the loop at `nums.length - parts` so every remaining part can receive at least one element.

### Java code



    public int splitArray(int[] nums, int k) {
        min = Integer.MAX_VALUE;
        solve(nums, 0, k, 0);
        return min;
    }

    private void solve(int[] nums, int start, int parts, int currentMax) {

        // The remaining elements form the final subarray.
        if (parts == 1) {
            int lastSum = 0;

            for (int i = start; i < nums.length; i++) {
                lastSum += nums[i];
            }

            int max = Math.max(currentMax, lastSum);
            min = Math.min(min, max);
            return;
        }

        int subarraySum = 0;

        // Leave at least one element for each remaining part.
        for (int end = start; end <= nums.length - parts; end++) {
            subarraySum += nums[end];

            int max = Math.max(currentMax, subarraySum);

            solve(nums, end + 1, parts - 1, max);
        }
    }
}
```

### Dry run: all valid partitions for k = 3

Input: `[7, 2, 5, 10, 8]`

| Partition | Subarray sums | Largest sum |
|---|---|---:|
| `[7] | [2] | [5,10,8]` | 7, 2, 23 | 23 |
| `[7] | [2,5] | [10,8]` | 7, 7, 18 | 18 |
| `[7] | [2,5,10] | [8]` | 7, 17, 8 | 17 |
| `[7,2] | [5] | [10,8]` | 9, 5, 18 | 18 |
| `[7,2] | [5,10] | [8]` | 9, 15, 8 | 15 |
| `[7,2,5] | [10] | [8]` | 14, 10, 8 | 14 |

Take the minimum of the largest sums:

```text
min(23, 18, 17, 18, 15, 14) = 14
```

### Important recursion observation

Each recursive invocation has its own local variables. When a child call returns, its parent resumes with its own saved local values and continues its loop.

For example, the first call's `subarraySum` becomes 7 after choosing `[7]`. The child call gets a separate `subarraySum = 0). When the child returns, the parent resumes and adds the next element, so its sum becomes `7 + 2 = 9`.

### Complexity

- **Time:** Exponential. There are `C(n - 1, k - 1)` valid partitions; the implementation also sums the final remaining subarray at each leaf.
- **Recursion space:** `O(k)`.

This approach is useful for understanding the partition choices but is too slow for large inputs.

---

## Approach 2: Dynamic Programming (Bottom-Up Tabulation)

### DP state

Define:

[
dp[i][j] = 	ext{minimum possible largest subarray sum for the first } i 	ext{ elements split into exactly } j 	ext{ parts}
]

Use a matrix of size `(n + 1) x (k + 1)`:
- Row `i`: number of elements considered.
- Column `j`: number of non-empty partitions.

### Base case

When there is only one partition, all first `i` elements belong to it:

[
dp[i][1] = prefix[i]
]

### Prefix sum

Build a prefix array where `prefix[i]` is the sum of the first `i` elements.

```java
int[] prefix = new int[n + 1];

for (int i = 0; i < n; i++) {
    prefix[i + 1] = prefix[i] + nums[i];
}
```

For a subarray from index `p` through `i - 1`:

[
sum(p, i-1) = prefix[i] - prefix[p]
]

### DP recurrence

Try every valid position `p) where the final subarray starts. The first `p` elements must already be divided into `j - 1` parts.

[
oxed{
dp[i][j] =
min_{j-1 le p < i}
maxleft(dp[p][j-1], prefix[i]-prefix[p]ight)
}
]

Meaning:
1. `dp[p][j - 1]`: best possible largest sum for the first `p` elements split into `j - 1` parts.
2. `prefix[i] - prefix[p]`: sum of the final subarray.
3. `max(...)`: largest subarray sum for this particular split.
4. `min(...)`: choose the split with the smallest largest sum.

### Step-by-step implementation

1. Build `prefix[]` so `prefix[i]` stores the sum of the first `i` elements.
2. Create `dp[n + 1][k + 1]` and initialize states to `Integer.MAX_VALUE` because we are minimizing.
3. Fill the one-part base case: `dp[i][1] = prefix[i]`.
4. Iterate `i` from 2 to `n` to choose how many elements are included.
5. Iterate `j` from 2 to `Math.min(i, k)` to choose the number of parts.
6. Try every valid split point `p` from `j - 1` to `i - 1`.
7. Calculate the final subarray sum as `prefix[i] - prefix[p]`.
8. For that split, take the maximum of the previous `j - 1`-part result and the final subarray sum.
9. Minimize `dp[i][j]` across all split points.
10. Return `dp[n][k]`.

### Java code


        int n = nums.length;

        int[] prefix = new int[n + 1];

        for (int i = 0; i < n; i++) {
            prefix[i + 1] = prefix[i] + nums[i];
        }

        int[][] dp = new int[n + 1][k + 1];

        for (int i = 0; i <= n; i++) {
            for (int j = 0; j <= k; j++) {
                dp[i][j] = Integer.MAX_VALUE;
            }
        }

        // Base case: one partition.
        for (int i = 1; i <= n; i++) {
            dp[i][1] = prefix[i];
        }

        for (int i = 2; i <= n; i++) {
            for (int j = 2; j <= Math.min(i, k); j++) {

                for (int p = j - 1; p < i; p++) {

                    int lastSum = prefix[i] - prefix[p];

                    int max = Math.max(
                        dp[p][j - 1],
                        lastSum
                    );

                    dp[i][j] = Math.min(dp[i][j], max);
                }
            }
        }

        return dp[n][k];
    }
}
```

### Understanding the three loops

| Loop | Meaning |
|---|---|
| `i` | Number of elements considered; selects the DP row. |
| `j` | Number of partitions; selects the DP column. |
| `p` | Number of elements assigned to the first `j - 1` partitions; also the start index of the last subarray in the prefix-sum representation. |

The condition `j <= Math.min(i, k)` prevents using more partitions than elements available or more than the required `k`.

The loop `p = j - 1` through `i - 1` ensures that the first `p` elements can form at least `j - 1` non-empty parts and the final subarray has at least one element.

### DP matrix for the example

Input: `nums = [7, 2, 5, 10, 8]`, `k = 3`.

| Elements (i) / Parts (j) | 1 part | 2 parts | 3 parts |
|---|---:|---:|---:|
| 1 | 7 | — | — |
| 2 | 9 | 7 | — |
| 3 | 14 | 7 | 7 |
| 4 | 24 | 14 | 10 |
| 5 | 32 | 18 | **14** |

Therefore:

[
dp[5][3] = 14
]

### Example calculation: dp[4][2]

For the first four elements `[7, 2, 5, 10]`, split into exactly 2 parts:

[
dp[4][2] =
min_{1 le p < 4}
max(dp[p][1], prefix[4]-prefix[p])
]

Prefix array: `[0, 7, 9, 14, 24, 32]`.

| p | Previous DP | Last subarray | Last sum | Maximum |
|---:|---:|---|---:|---:|
| 1 | dp[1][1] = 7 | `[2,5,10]` | 17 | 17 |
| 2 | dp[2][1] = 9 | `[5,10]` | 15 | 15 |
| 3 | dp[3][1] = 14 | `[10]` | 10 | 14 |

[
dp[4][2] = min(17, 15, 14) = 14
]

### Complexity

- **Time:** `O(k * n^2)`.
- **Space:** `O(n * k)` for the DP matrix, plus `O(n)` for prefix sums.

This is bottom-up DP (tabulation). Memoization is the top-down recursive version with cached states.

---

## Approach 3: Binary Search on Answer + Greedy

### Idea

Instead of generating every partition, binary-search the answer: the maximum allowed sum for any subarray.

For a candidate maximum sum, greedily place each number into the current subarray while the sum stays within the limit. If adding the next number would exceed the limit, start a new subarray.

### Search boundaries

For non-negative input values:

- `low` = largest element. The answer cannot be smaller than the largest individual element.
- `high` = sum of all elements. One subarray containing the entire array is always within this limit.

For `[7, 2, 5, 10, 8]`:

```text
low = 10
high = 32
```

### Greedy feasibility check

For a candidate `maxSum`:
- Start with one part and `currentSum = 0`.
- If `currentSum + num <= maxSum`, add the number to the current part.
- Otherwise, start a new part with this number.
- The candidate is feasible when the number of parts required is at most `k`.

We check `parts <= k`, not only `parts == k`. If a candidate permits fewer than `k` parts, a part can be split further into non-empty subarrays without increasing any subarray sum, as long as `k <= n).

### Greedy dry run: maxSum = 15

Input: `[7, 2, 5, 10, 8]`.

| Number | Attempted sum | Decision | Current subarray sum | Parts |
|---:|---:|---|---:|---:|
| 7 | 0 + 7 = 7 | Add | 7 | 1 |
| 2 | 7 + 2 = 9 | Add | 9 | 1 |
| 5 | 9 + 5 = 14 | Add | 14 | 1 |
| 10 | 14 + 10 = 24 | Exceeds 15; start new part with 10 | 10 | 2 |
| 8 | 10 + 8 = 18 | Exceeds 15; start new part with 8 | 8 | 3 |

Result:

```text
[7, 2, 5] | [10] | [8]
```

Three parts are required, so candidate 15 is valid for `k = 3`.

### Step-by-step implementation

1. Set `low` to the largest element and `high` to the total array sum.
2. Binary-search this range for the smallest feasible maximum subarray sum.
3. For each `mid`, call `canSplit(nums, k, mid)` to test whether the array can be split within that limit.
4. In `canSplit`, begin with one part and a current sum of zero.
5. Add each number to the current part if doing so does not exceed `maxSum`.
6. Otherwise, start a new part with that number and increment the part count.
7. If the required number of parts is at most `k`, the candidate is feasible; move `high` down to search for a smaller answer.
8. If it needs more than `k` parts, move `low` up.
9. When `low == high`, that value is the minimum feasible maximum sum.

### Java code



        int low = 0;
        int high = 0;

        // Search range: largest element to total sum.
        for (int num : nums) {
            low = Math.max(low, num);
            high += num;
        }

        // Binary search for the minimum feasible maximum sum.
        while (low < high) {

            int mid = low + (high - low) / 2;

            if (canSplit(nums, k, mid)) {
                // Candidate works; try a smaller maximum sum.
                high = mid;
            } else {
                // Candidate needs too many parts; increase the limit.
                low = mid + 1;
            }
        }

        return low;
    }

    private boolean canSplit(int[] nums, int k, int maxSum) {

        int parts = 1;
        int currentSum = 0;

        for (int num : nums) {

            if (currentSum + num > maxSum) {
                parts++;
                currentSum = num;
            } else {
                currentSum += num;
            }
        }

        return parts <= k;
    }
}
```

### Binary search dry run

Input: `nums = [7, 2, 5, 10, 8]`, `k = 3`.

| Iteration | low | high | mid | Parts required | Decision |
|---:|---:|---:|---:|---:|---|
| 1 | 10 | 32 | 21 | 2 | Valid → high = 21 |
| 2 | 10 | 21 | 15 | 3 | Valid → high = 15 |
| 3 | 10 | 15 | 12 | 4 | Invalid → low = 13 |
| 4 | 13 | 15 | 14 | 3 | Valid → high = 14 |
| 5 | 13 | 14 | 13 | 4 | Invalid → low = 14 |

Now `low == high == 14`, so the binary search stops.

[
oxed{answer = 14}
]

### Why binary search works

If a maximum allowed sum is feasible, any larger maximum is also feasible. If a maximum is infeasible, any smaller maximum is also infeasible.

This creates a monotonic pattern:

```text
Infeasible  Infeasible  |  Feasible  Feasible  Feasible
                         ^
                  Minimum feasible value
```

Binary search finds the first feasible value.

### Complexity

Let `S` be the sum of all elements.

- **Time:** `O(n * log S)`.
- **Auxiliary space:** `O(1)`.

---

## Approach comparison

| Approach | Time | Auxiliary space | Main idea |
|---|---:|---:|---|
| Brute force recursion | Exponential | `O(k)` | Explore every valid partition |
| Bottom-up DP | `O(k * n^2)` | `O(n * k)` | Reuse optimal results for smaller prefixes |
| Binary Search + Greedy | `O(n * log S)` | `O(1)` | Binary-search the answer and check feasibility |

## Interview discussion

A good way to explain the progression:

1. **Brute force:** Try every possible partition and minimize the largest subarray sum.
2. **Dynamic Programming:** Store the best result for each prefix and partition count, avoiding repeated subproblem calculations.
3. **Binary Search + Greedy:** Search the possible answer range and greedily check whether a candidate maximum sum can be achieved using at most `k` parts.

For the most efficient solution, use **Binary Search + Greedy**.

## Edge cases to test

| Input | k | Expected output |
|---|---:|---:|
| `[7, 2, 5, 10, 8]` | 2 | 18 |
| `[7, 2, 5, 10, 8]` | 3 | 14 |
| `[1, 2, 3, 4, 5]` | 2 | 9 |
| `[1, 4, 4]` | 3 | 4 |
| `[1, 2, 3, 4, 5]` | 5 | 5 |

