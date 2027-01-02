# Q3. Merge Intervals

**LeetCode:** [56. Merge Intervals](https://leetcode.com/problems/merge-intervals/)  
**Topics:** Array, Sorting, Intervals, QuickSort (sorting implementation)  
**Difficulty:** Medium

---

## Problem

Given an array of intervals where each interval is represented as `[start, end]`, merge all overlapping intervals and return an array of the non-overlapping intervals that cover all the intervals in the input.

Two intervals overlap when the next interval's start is less than or equal to the current interval's end. Intervals that touch at an endpoint are also considered overlapping.

### Examples

**Example 1**

```text
Input:  [[1,3], [2,6], [8,10], [15,18]]
Output: [[1,6], [8,10], [15,18]]
```

`[1,3]` and `[2,6]` overlap, so they merge into `[1,6]`.

**Example 2**

```text
Input:  [[1,4], [4,5]]
Output: [[1,5]]
```

The intervals overlap because the first interval ends at 4 and the second starts at 4.

**Example 3**

```text
Input:  [[4,7], [1,4]]
Output: [[1,7]]
```

Sort by start first, then merge.

---

## Core idea

First sort the intervals by their starting values. Once sorted, we only need to compare the next interval with the current merged interval.

Maintain two variables:

- `start`: start of the current merged interval.
- `end`: end of the current merged interval.

For every next interval:

1. **Overlapping:** If `intervals[i][0] <= end`, extend the current interval:
   `end = Math.max(end, intervals[i][1])`.
2. **Not overlapping:** The current interval is complete. Add `[start, end]` to the answer, then initialize `start` and `end` from the next interval.
3. After the loop, add the last pending interval because there is no next interval to trigger the non-overlapping case.

---

## Approach 1: Built-in Sorting + Merge

### Step-by-step implementation

1. Create a `List<int[]>` to store the merged intervals because the final number of intervals is not known in advance.
2. Sort the input intervals by their start value in ascending order.
3. Initialize `start` and `end` from the first interval.
4. Traverse the sorted intervals starting at index 1.
5. If the next interval starts at or before `end`, it overlaps; extend the current end with `Math.max(end, intervals[i][1])`.
6. Otherwise, add the completed current interval to the answer list, then initialize `start` and `end` from the next interval.
7. After the loop, add the final pending interval because no later interval remains to trigger the `else` block.
8. Convert the list to `int[][]` using `toArray` and return it.

### Java code



        List<int[]> ans = new ArrayList<>();

        // Sort intervals by their starting value.
        Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));

        // Track the current merged interval.
        int start = intervals[0][0];
        int end = intervals[0][1];

        for (int i = 1; i < intervals.length; i++) {

            // The next interval overlaps with the current interval.
            if (intervals[i][0] <= end) {
                end = Math.max(end, intervals[i][1]);
            } else {
                // Current interval is complete; save it.
                ans.add(new int[]{start, end});

                // Start tracking the next interval.
                start = intervals[i][0];
                end = intervals[i][1];
            }
        }

        // Add the final pending interval.
        ans.add(new int[]{start, end});

        // Convert List<int[]> into int[][].
        return ans.toArray(new int[ans.size()][]);
    }
}
```

### Dry run

Input:

```text
[[1,3], [2,6], [8,10], [15,18]]
```

After sorting by start:

```text
[[1,3], [2,6], [8,10], [15,18]]
```

Initially, `start = 1` and `end = 3`.

| Step | Next interval | Check | Action | Current interval | Answer list |
|---:|---|---|---|---|---|
| Initial | — | — | Initialize | `[1,3]` | `[]` |
| 1 | `[2,6]` | `2 <= 3` | Overlap; update end to 6 | `[1,6]` | `[]` |
| 2 | `[8,10]` | `8 <= 6` is false | Save `[1,6]`; start next | `[8,10]` | `[[1,6]]` |
| 3 | `[15,18]` | `15 <= 10` is false | Save `[8,10]`; start next | `[15,18]` | `[[1,6], [8,10]]` |
| End | — | — | Save final pending interval | — | `[[1,6], [8,10], [15,18]]` |

**Output**

```text
[[1,6], [8,10], [15,18]]
```

### Why add to the answer inside `else`?

The `else` block means the next interval does not overlap with the current merged interval. Therefore, the current interval is complete and can safely be added to the answer.

We do not add an interval immediately after an overlap because a later interval may overlap with the merged result too.

For example:

```text
[[1,4], [2,3], [3,6]]
```

- Start with current interval `[1,4]`.
- `[2,3]` overlaps, so the current interval remains `[1,4]`.
- `[3,6]` also overlaps with the current merged interval, so update end to 6.
- Add `[1,6]` after the loop.

Output: `[[1,6]]`.

---

## Why use List<int[]> instead of int[][] for the answer?

The number of merged intervals is not known in advance.

`List<int[]>` stores one complete interval (an integer array) per list element:

```java
List<int[]> ans = new ArrayList<>();

ans.add(new int[]{1, 6});
ans.add(new int[]{8, 10});
```

- `ans.get(0)` returns the first interval array: `[1, 6]`.
- `ans.get(0)[0]` returns `1`.
- `ans.get(0)[1]` returns `6`.

Finally, convert the list to the required return type:

```java
return ans.toArray(new int[ans.size()][]);
```

An `int[][]` answer is also possible, but then we must maintain a separate count of rows filled and copy only those rows before returning.

---

## Approach 2: Own QuickSort + Merge

The merging logic is unchanged. Only replace Java's built-in sorting with our own QuickSort.

We use **Lomuto partition**, selecting the last interval's starting value as the pivot. When swapping, swap complete `int[]` rows so that each start and end stay together.

### Step-by-step implementation

1. Implement QuickSort to sort the interval rows by their start values.
2. In `quickSort`, partition the current range and recursively sort the left and right ranges around the pivot.
3. In `partition`, choose the last interval's start value as the pivot.
4. Scan the range and move intervals whose start is less than or equal to the pivot to the left side.
5. Swap complete `int[]` rows, not individual start/end values, so each interval stays intact.
6. Place the pivot row at its final sorted position and return that index.
7. Once sorting is complete, use the same merge procedure as Approach 1: initialize the current interval, merge overlaps, and save completed intervals.
8. Add the final pending interval and convert the answer list to `int[][]`.

### Java code



        List<int[]> ans = new ArrayList<>();

        // Sort intervals by start using our own QuickSort.
        quickSort(intervals, 0, intervals.length - 1);

        int start = intervals[0][0];
        int end = intervals[0][1];

        for (int i = 1; i < intervals.length; i++) {

            if (intervals[i][0] <= end) {
                end = Math.max(end, intervals[i][1]);
            } else {
                ans.add(new int[]{start, end});

                start = intervals[i][0];
                end = intervals[i][1];
            }
        }

        ans.add(new int[]{start, end});

        return ans.toArray(new int[ans.size()][]);
    }

    private void quickSort(int[][] arr, int low, int high) {

        if (low < high) {
            int pivotIndex = partition(arr, low, high);

            quickSort(arr, low, pivotIndex - 1);
            quickSort(arr, pivotIndex + 1, high);
        }
    }

    private int partition(int[][] arr, int low, int high) {

        int pivot = arr[high][0];
        int i = low - 1;

        for (int j = low; j < high; j++) {

            if (arr[j][0] <= pivot) {
                i++;

                // Swap complete interval rows.
                int[] temp = arr[i];
                arr[i] = arr[j];
                arr[j] = temp;
            }
        }

        // Place pivot in its correct position.
        int[] temp = arr[i + 1];
        arr[i + 1] = arr[high];
        arr[high] = temp;

        return i + 1;
    }
}
```

### QuickSort example

Input:

```text
[[4,7], [1,4], [8,10], [2,6]]
```

Sort by the first element of each interval. The sorted order is:

```text
[[1,4], [2,6], [4,7], [8,10]]
```

QuickSort rearranges complete rows, not individual numbers. This preserves each interval's start and end values.

---

## Complexity analysis

Let `n` be the number of intervals.

### Built-in sorting approach

| Operation | Time |
|---|---:|
| Sort intervals | `O(n log n)` |
| Merge intervals | `O(n)` |
| Convert list to array | `O(n)` |
| **Total** | **`O(n log n)`** |

- **Auxiliary space:** Java's object-array sorting uses auxiliary space; the answer itself takes `O(n)` space.
- **Output space:** `O(n)`.

### Own QuickSort approach

| Case | Sorting time | Total time including merge |
|---|---:|---:|
| Best | `O(n log n)` | `O(n log n)` |
| Average | `O(n log n)` | `O(n log n)` |
| Worst | `O(n^2)` | `O(n^2)` |

- **QuickSort recursion stack:** `O(log n)` average, `O(n)` worst case.
- **Output space:** `O(n)`.
- Partitioning itself rearranges rows in place.

### Comparison

| Sorting choice | Average total time | Worst total time |
|---|---:|---:|
| Java `Arrays.sort()` | `O(n log n)` | `O(n log n)` |
| Our Lomuto QuickSort | `O(n log n)` | `O(n^2)` |

For the standard LeetCode solution, built-in sorting is the simpler choice. Implementing QuickSort separately is useful for learning sorting and partitioning.

---

## Edge cases

| Input | Expected output | Reason |
|---|---|---|
| `[[1,5]]` | `[[1,5]]` | Only one interval |
| `[[1,4], [4,5]]` | `[[1,5]]` | Touching endpoints overlap |
| `[[1,4], [2,3], [3,6]]` | `[[1,6]]` | Chained overlap |
| `[[4,7], [1,4]]` | `[[1,7]]` | Input needs sorting |
| `[[1,2], [3,4]]` | `[[1,2], [3,4]]` | No overlap |

The problem constraints guarantee at least one interval, so initializing `start` and `end` from `intervals[0]` is valid.

---

## Interview takeaway

1. Sort intervals by their starting values.
2. Maintain the current merged interval using `start` and `end`.
3. If `nextStart <= end`, merge by extending `end` with `Math.max()`.
4. Otherwise, save the completed interval and start tracking the next one.
5. Add the final pending interval after the loop.

**Key condition:** `intervals[i][0] <= end`

**Recommended solution:** Built-in sorting + one-pass merging, with total time complexity `O(n log n)`.
