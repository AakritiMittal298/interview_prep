# LeetCode 1235 — Maximum Profit in Job Scheduling

**Topics:** Array, Sorting, Binary Search, Dynamic Programming  
**Pattern:** Weighted Interval Scheduling — Sort + Binary Search + DP  
**Difficulty:** Hard

## Problem

Given three arrays `startTime`, `endTime`, and `profit`, choose a subset of jobs such that no selected jobs overlap and the total profit is maximized.

A job starting exactly when another job ends is compatible:

`nextStartTime >= currentEndTime`

## Example

```text
startTime = [1, 2, 3, 4]
endTime   = [3, 5, 4, 6]
profit    = [20, 100, 30, 40]

Output: 100
```

The best choice is Job B (2–5), with profit 100.  
Alternatively, A + C + D gives 20 + 30 + 40 = 90.

## Approach: Sorting + Binary Search + Bottom-up DP

### Step 1: Combine the input arrays

Create one row per job so its start, end, and profit stay together.

```java
int[][] jobs = new int[n][3];

for (int i = 0; i < n; i++) {
    jobs[i][0] = startTime[i];
    jobs[i][1] = endTime[i];
    jobs[i][2] = profit[i];
}
```

- `jobs[i][0]`: start time
- `jobs[i][1]`: end time
- `jobs[i][2]`: profit

### Step 2: Sort by start time

```java
Arrays.sort(jobs, (a, b) -> Integer.compare(a[0], b[0]));
```

Sorting makes the start times monotonic, which allows binary search.

### Step 3: Find the next compatible job

For each job `i`, find the first later job whose start time is at least the current job's end time:

`jobs[next][0] >= jobs[i][1]`

Search from `i + 1`. If no compatible job exists, return `n`.

This is a lower-bound binary search: find the first value greater than or equal to the target.

```java
private int findNextJob(int[][] jobs, int low, int target) {
    int high = jobs.length;

    while (low < high) {
        int mid = low + (high - low) / 2;

        if (jobs[mid][0] >= target) {
            high = mid;
        } else {
            low = mid + 1;
        }
    }

    return low;
}
```

For the example after sorting:

| Index | Job | Start | End | Profit | nextIndex |
|---:|---|---:|---:|---:|---:|
| 0 | A | 1 | 3 | 20 | 2 |
| 1 | B | 2 | 5 | 100 | 4 |
| 2 | C | 3 | 4 | 30 | 3 |
| 3 | D | 4 | 6 | 40 | 4 |

So `nextIndex = [2, 4, 3, 4]`. Index `n` means there is no compatible job.

### Step 4: Define the DP state

`dp[i]` = maximum profit obtainable by considering jobs from index `i` through `n - 1`.

Base case:

`dp[n] = 0`

The array has size `n + 1`, so the no-next-job result `n` safely refers to this base case.

### Step 5: Take or skip

For job `i`:

- **Take:** earn its profit and continue from the next compatible job.
  `take = jobs[i][2] + dp[nextIndex]`
- **Skip:** ignore it and consider the next sorted job.
  `skip = dp[i + 1]`

Transition:

`dp[i] = max(take, skip)`

Fill the DP array from right to left because the states at larger indices must already be computed.

### Step 6: Return the answer

`dp[0]` is the maximum profit considering all jobs.

## DP dry run

| Index | Job | Take | Skip | dp[i] |
|---:|---|---:|---:|---:|
| 4 | Base case | — | — | 0 |
| 3 | D | 40 + dp[4] = 40 | 0 | 40 |
| 2 | C | 30 + dp[3] = 70 | dp[3] = 40 | 70 |
| 1 | B | 100 + dp[4] = 100 | dp[2] = 70 | 100 |
| 0 | A | 20 + dp[2] = 90 | dp[1] = 100 | 100 |

Answer: `dp[0] = 100`.

## Complete Java solution

```java
import java.util.Arrays;

class Solution {

    public int jobScheduling(int[] startTime, int[] endTime, int[] profit) {
        int n = startTime.length;

        // Step 1: Combine start time, end time, and profit.
        int[][] jobs = new int[n][3];

        for (int i = 0; i < n; i++) {
            jobs[i][0] = startTime[i];
            jobs[i][1] = endTime[i];
            jobs[i][2] = profit[i];
        }

        // Step 2: Sort jobs by start time.
        Arrays.sort(jobs, (a, b) -> Integer.compare(a[0], b[0]));

        // Step 3: Bottom-up DP.
        int[] dp = new int[n + 1];

        for (int i = n - 1; i >= 0; i--) {
            // Step 4: Find first job starting at or after this job ends.
            int nextIndex = findNextJob(jobs, i + 1, jobs[i][1]);

            // Step 5: Compare taking this job with skipping it.
            int take = jobs[i][2] + dp[nextIndex];
            int skip = dp[i + 1];

            dp[i] = Math.max(take, skip);
        }

        return dp[0];
    }

    // Returns the first index j >= low where jobs[j][0] >= target.
    // Returns jobs.length if no such job exists.
    private int findNextJob(int[][] jobs, int low, int target) {
        int high = jobs.length;

        while (low < high) {
            int mid = low + (high - low) / 2;

            if (jobs[mid][0] >= target) {
                high = mid;
            } else {
                low = mid + 1;
            }
        }

        return low;
    }
}
```

## Complexity

- Combining jobs: O(n)
- Sorting: O(n log n)
- One binary search per job: O(n log n)
- DP: O(n)
- **Total time: O(n log n)**
- **Auxiliary space: O(n)** for the jobs and DP arrays.

## Key interview takeaways

1. This is **Weighted Interval Scheduling**.
2. Sorting by start time lets us binary-search the next compatible job.
3. Compatibility is `nextStart >= currentEnd`; equal endpoints are allowed.
4. Greedily choosing the highest-profit or earliest-ending job is not always optimal.
5. DP compares **take** versus **skip**.
6. The binary search must find the *first* compatible job, not just any compatible job.
