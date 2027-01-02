# Q1. Sliding Window Maximum

**LeetCode:** [239. Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/)  
**Topics:** Array, Queue, Sliding Window, Heap (Priority Queue), Monotonic Queue, Range Maximum Query  
**Difficulty:** Hard

---

## Problem

Given an integer array `nums) and a window size `k), move a window of size `k) from the beginning to the end of the array, one position at a time.

Return the maximum value in every window.

### Example

**Input**
```text
nums = [1, 3, -1, -3, 5, 3, 6, 7]
k = 3
```

**Output**
```text
[3, 3, 5, 5, 6, 7]
```

**Window-by-window explanation**

| Window | Maximum |
|---|---:|
| [1, 3, -1] | 3 |
| [3, -1, -3] | 3 |
| [-1, -3, 5] | 5 |
| [-3, 5, 3] | 5 |
| [5, 3, 6] | 6 |
| [3, 6, 7] | 7 |

There are `n - k + 1` windows, so the result array has that length.

---

## Approach 1: Brute Force

### Idea

For every window:
1. Start with `max = Integer.MIN_VALUE`.
2. Visit all `k) elements in that window.
3. Update the maximum.
4. Store it in the result array.

### Step-by-step implementation

1. Read the array length `n` and create a result array of size `n - k + 1`, because that is the number of windows.
2. Move the window's starting index `i` from `0` through `n - k`.
3. For each window, initialize `max` to `Integer.MIN_VALUE`.
4. Scan its `k` elements using `j` from `i` to `i + k - 1`.
5. Update `max` with `Math.max(max, nums[j])` for each element.
6. Store the maximum in `result[i]`.
7. Return the result after all windows have been processed.

### Java code


        int n = nums.length;

        if (k > n) {
            return new int[0];
        }

        int[] result = new int[n - k + 1];

        for (int i = 0; i <= n - k; i++) {
            int max = Integer.MIN_VALUE;

            for (int j = i; j < i + k; j++) {
                max = Math.max(max, nums[j]);
            }

            result[i] = max;
        }

        return result;
    }
}
```

### Dry run

Input: `nums = [1, 3, -1, -3, 5, 3, 6, 7]), `k = 3).

| Window start `i` | Elements checked | Maximum stored |
|---:|---|---:|
| 0 | [1, 3, -1] | 3 |
| 1 | [3, -1, -3] | 3 |
| 2 | [-1, -3, 5] | 5 |
| 3 | [-3, 5, 3] | 5 |
| 4 | [5, 3, 6] | 6 |
| 5 | [3, 6, 7] | 7 |

Output: `[3, 3, 5, 5, 6, 7]).

### Complexity

- **Time:** `O((n-k+1) * k)`, commonly written as `O(n*k)). There are `n-k+1` windows and each scans `k` elements.
- **Auxiliary space:** `O(1)), excluding the output array.
- **Output space:** `O(n-k+1)`.

This approach is easy to understand but can be too slow for large inputs.

---

## Approach 2: Max Heap (Priority Queue)

### Idea

Use a max heap to keep the largest value at the top. Store each item as a pair:

`{value, index}`

- `pair[0]`: number from `nums`.
- `pair[1]`: its original index.
- The value is used to order the max heap.
- The index tells us whether an element is still inside the current window.

In Java, `PriorityQueue` is a min heap by default. This comparator makes it a max heap:

```java
PriorityQueue<int[]> pq = new PriorityQueue<>(
    (a, b) -> Integer.compare(b[0], a[0])
);
```

### Step-by-step implementation

1. Create a result array of size `n - k + 1`.
2. Create a max heap of pairs `{value, index}`. The comparator orders larger values first.
3. Insert all elements of the first window into the heap.
4. The heap top is the maximum of the first window; store its value in `result[0]`.
5. For each subsequent index `i`, insert the incoming pair `{nums[i], i}`.
6. Calculate the new window's starting index as `i - k + 1`.
7. While the heap top has an index smaller than the window start, remove it with `poll()`. These entries have expired.
8. Store the value at the heap top in the result position matching the current window start.
9. Return the result after all windows have been processed.

**Why store indices?** Values alone cannot tell whether an entry still belongs to the current window. The index lets us detect expired entries. Removal is lazy: an expired entry is removed when it reaches the heap top.

### Java code


        int n = nums.length;

        if (k <= 0 || k > n) {
            return new int[0];
        }

        int[] result = new int[n - k + 1];

        // Max heap: each entry is {value, originalIndex}.
        PriorityQueue<int[]> pq = new PriorityQueue<>(
            (a, b) -> Integer.compare(b[0], a[0])
        );

        // Add the first window.
        for (int i = 0; i < k; i++) {
            pq.offer(new int[]{nums[i], i});
        }

        // Maximum of the first window.
        result[0] = pq.peek()[0];

        // Add one incoming element for each subsequent window.
        for (int i = k; i < n; i++) {
            pq.offer(new int[]{nums[i], i});

            int windowStart = i - k + 1;

            // Lazily remove expired entries when they reach the heap top.
            while (!pq.isEmpty() && pq.peek()[1] < windowStart) {
                pq.poll();
            }

            result[windowStart] = pq.peek()[0];
        }

        return result;
    }
}
```

### Important: lazy removal

When an element leaves the window, it does not have to be the heap's top element. Java's `pq.remove(value)` searches for a matching element and takes linear time in the heap size.

Instead, we store indices and remove an expired entry when it reaches the top:

```java
while (!pq.isEmpty() && pq.peek()[1] < windowStart) {
    pq.poll();
}
```

An index smaller than `windowStart` is outside the current window. Expired entries below the top can remain temporarily: they cannot affect the maximum while a larger valid entry is above them. They are discarded if and when they reach the top.

**Note:** The heap may contain expired entries, so its size can grow to `O(n)), not just `O(k)).

### Dry run

Input: `nums = [1, 3, -1, -3, 5, 3, 6, 7]), `k = 3).

The heap is ordered by value; the table shows its top and the current window start. Its internal array layout is not necessarily fully sorted.

| Window | Inserted pair | Window start | Heap top after cleanup | Maximum |
|---|---|---:|---|---:|
| [1, 3, -1] | (1,0), (3,1), (-1,2) | 0 | (3,1) | 3 |
| [3, -1, -3] | (-3,3) | 1 | (3,1) | 3 |
| [-1, -3, 5] | (5,4) | 2 | (5,4) | 5 |
| [-3, 5, 3] | (3,5) | 3 | (5,4) | 5 |
| [5, 3, 6] | (6,6) | 4 | (6,6) | 6 |
| [3, 6, 7] | (7,7) | 5 | (7,7) | 7 |

Output: `[3, 3, 5, 5, 6, 7]`.

**Observation:** For this particular input, no expired entry reaches the heap top during the shown windows, so the cleanup loop does not remove anything. That is expected. Lazy removal happens only when an expired entry reaches the top.

### Complexity

Let the heap contain at most `O(n)` entries.

- `offer()`: `O(log n)`.
- `peek()`: `O(1)`.
- `poll()`: `O(log n)`.
- Each element is inserted once and can be polled at most once. Across the whole algorithm there are at most `n` polls.

**Total time:** `O(n log n)).  
**Auxiliary space:** `O(n)) for the heap.  
**Output space:** `O(n-k+1)).

---

## Approach 3: Monotonic Deque (Optimal)

### Idea

Use a deque to store **indices**, while keeping their corresponding values in decreasing order from front to back.

For the current window:

- The front index points to the maximum value.
- Remove expired indices from the front.
- Remove smaller or equal values from the back when a newer, larger value arrives.
- Add the current index at the back.

Why can a smaller value at the back be removed? A newer value that is greater than or equal to it will remain in the window at least as long as the older value. The older, smaller value therefore cannot become the maximum before the newer value expires.

### The two key conditions

**1. Remove expired indices from the front**

```java
while (!deque.isEmpty() && deque.peekFirst() <= i - k) {
    deque.pollFirst();
}
```

The current window ends at index `i` and starts at `i-k+1`. Therefore, indices `<= i-k` are outside the window.

Example: when `i = 4) and `k = 3), the window indices are `[2, 3, 4]`. Index `1` is expired because `1 <= 4-3`.

**2. Remove smaller or equal values from the back**

```java
while (!deque.isEmpty() && nums[deque.peekLast()] <= nums[i]) {
    deque.pollLast();
}
```

Compare the value at the last stored index with the incoming value. Remove the last index while its value is smaller than or equal to the incoming value. This keeps values decreasing from front to back.

Example: deque values `[9, 7, 4]), incoming value `6`:
- `4 <= 6`: remove 4.
- `7 <= 6`: false; stop.
- Add 6.
- New deque values: `[9, 7, 6]`.

### Step-by-step implementation

1. Create a result array and an empty deque. Store **indices**, not values, in the deque.
2. Iterate through the array with index `i`.
3. **Remove expired indices from the front:** while `deque.peekFirst() <= i - k`, remove the front. The current window starts at `i - k + 1`.
4. **Maintain decreasing values:** while the deque is not empty and `nums[deque.peekLast()] <= nums[i]`, remove the back. The incoming value is at least as large and is newer, so the removed index can never become a future window maximum.
5. Add the current index at the back.
6. Once `i >= k - 1`, the first complete window has formed. The front index points to its maximum, so store `nums[deque.peekFirst()]` at `result[i - k + 1]`.
7. Continue until the array ends, then return the result.

**Deque invariant:** Indices increase from front to back, while their corresponding values decrease from front to back. Therefore, the front always identifies the current window maximum.

### Java code


        int n = nums.length;

        if (k <= 0 || k > n) {
            return new int[0];
        }

        int[] result = new int[n - k + 1];
        Deque<Integer> deque = new ArrayDeque<>();

        for (int i = 0; i < n; i++) {

            // 1. Remove indices that are outside the current window.
            while (!deque.isEmpty() && deque.peekFirst() <= i - k) {
                deque.pollFirst();
            }

            // 2. Maintain decreasing values from front to back.
            while (!deque.isEmpty()
                    && nums[deque.peekLast()] <= nums[i]) {
                deque.pollLast();
            }

            // 3. Add the current index.
            deque.offerLast(i);

            // 4. A complete window exists once i >= k - 1.
            if (i >= k - 1) {
                result[i - k + 1] = nums[deque.peekFirst()];
            }
        }

        return result;
    }
}
```

### Complete dry run

Input: `nums = [1, 3, -1, -3, 5, 3, 6, 7]), `k = 3).

Deque stores indices. The values column makes the decreasing order visible.

**i = 0, value = 1**
- Deque is empty, so neither removal condition runs.
- Insert index 0.
- Deque indices: `[0]`.
- Deque values: `[1]`.
- First window is not complete because `0 < k-1`.

**i = 1, value = 3**
- Expired check: front index `0 <= 1-3` → `0 <= -2`, false.
- Back check: `nums[0] <= nums[1]` → `1 <= 3`, true. Remove index 0.
- Insert index 1.
- Deque indices: `[1]`.
- Deque values: `[3]`.
- First window is not complete because `1 < k-1`.

**i = 2, value = -1**
- Expired check: `1 <= 2-3` → `1 <= -1`, false.
- Back check: `nums[1] <= nums[2]` → `3 <= -1`, false.
- Insert index 2.
- Deque indices: `[1, 2]`.
- Deque values: `[3, -1]`.
- Window: `[1, 3, -1]`.
- Maximum: `nums[1] = 3`.
- Result: `[3]`.

**i = 3, value = -3**
- Expired check: `1 <= 3-3` → `1 <= 0`, false.
- Back check: `nums[2] <= nums[3]` → `-1 <= -3`, false.
- Insert index 3.
- Deque indices: `[1, 2, 3]`.
- Deque values: `[3, -1, -3]`.
- Window: `[3, -1, -3]`.
- Maximum: `nums[1] = 3`.
- Result: `[3, 3]`.

**i = 4, value = 5**
- Expired check: `1 <= 4-3` → `1 <= 1`, true. Remove index 1.
- Back check: `nums[3] <= nums[4]` → `-3 <= 5`, true. Remove index 3.
- Check again: `nums[2] <= nums[4]` → `-1 <= 5`, true. Remove index 2.
- Deque is now empty. Insert index 4.
- Deque indices: `[4]`.
- Deque values: `[5]`.
- Window: `[-1, -3, 5]`.
- Maximum: `nums[4] = 5`.
- Result: `[3, 3, 5]`.

**i = 5, value = 3**
- Expired check: `4 <= 5-3` → `4 <= 2`, false.
- Back check: `nums[4] <= nums[5]` → `5 <= 3`, false.
- Insert index 5.
- Deque indices: `[4, 5]`.
- Deque values: `[5, 3]`.
- Window: `[-3, 5, 3]`.
- Maximum: `nums[4] = 5`.
- Result: `[3, 3, 5, 5]`.

**i = 6, value = 6**
- Expired check: `4 <= 6-3` → `4 <= 3`, false.
- Back check: `nums[5] <= nums[6]` → `3 <= 6`, true. Remove index 5.
- Check again: `nums[4] <= nums[6]` → `5 <= 6`, true. Remove index 4.
- Insert index 6.
- Deque indices: `[6]`.
- Deque values: `[6]`.
- Window: `[5, 3, 6]`.
- Maximum: `nums[6] = 6`.
- Result: `[3, 3, 5, 5, 6]`.

**i = 7, value = 7**
- Expired check: `6 <= 7-3` → `6 <= 4`, false.
- Back check: `nums[6] <= nums[7]` → `6 <= 7`, true. Remove index 6.
- Insert index 7.
- Deque indices: `[7]`.
- Deque values: `[7]`.
- Window: `[3, 6, 7]`.
- Maximum: `nums[7] = 7`.
- Result: `[3, 3, 5, 5, 6, 7]`.

### Dry-run summary

| i | Current value | Deque indices | Deque values | Maximum added |
|---:|---:|---|---|---:|
| 0 | 1 | [0] | [1] | — |
| 1 | 3 | [1] | [3] | — |
| 2 | -1 | [1, 2] | [3, -1] | 3 |
| 3 | -3 | [1, 2, 3] | [3, -1, -3] | 3 |
| 4 | 5 | [4] | [5] | 5 |
| 5 | 3 | [4, 5] | [5, 3] | 5 |
| 6 | 6 | [6] | [6] | 6 |
| 7 | 7 | [7] | [7] | 7 |

Output: `[3, 3, 5, 5, 6, 7]`.

### Complexity

- **Time:** `O(n)). Every index is inserted once and removed at most once. Although there are `while` loops inside the `for` loop, the total number of deque removals across the full run is at most `n).
- **Auxiliary space:** `O(k)). The deque contains at most one index per element in the current window.
- **Output space:** `O(n-k+1)).

---

## Approach comparison

| Approach | Time | Auxiliary space | Key idea |
|---|---:|---:|---|
| Brute force | `O(n*k)` | `O(1)` | Scan every window |
| Priority Queue | `O(n log n)` | `O(n)` | Max heap of value/index pairs; lazy removal |
| Monotonic Deque | `O(n)` | `O(k)` | Decreasing values; maximum at front |

## Interview discussion

A good way to explain the progression:

1. **Brute force:** Recompute the maximum by scanning every window. It is simple, but repeats work.
2. **Priority Queue:** Keep the largest value available at the top. Store indices to identify expired entries; lazy removal avoids searching the heap for each outgoing value.
3. **Monotonic Deque:** Remove older values that are smaller than a newer value. This keeps only useful candidates in decreasing order, so the maximum is always at the front.

For an optimal solution, use the Monotonic Deque approach.

## Edge cases to test

| Input | k | Expected output |
|---|---:|---|
| `[1]` | 1 | `[1]` |
| `[1, 3]` | 2 | `[3]` |
| `[3, 3, 3, 3]` | 2 | `[3, 3, 3]` |
| `[9, 8, 7, 6]` | 2 | `[9, 8, 7]` |
| `[-4, -2, -5, -1]` | 2 | `[-2, -2, -1]` |
| `[1, 3, -1, -3, 5, 3, 6, 7]` | 3 | `[3, 3, 5, 5, 6, 7]` |

LeetCode guarantees `1 <= k <= nums.length`. The code above also guards against invalid `k) values.
