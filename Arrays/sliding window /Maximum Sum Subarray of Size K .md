# Maximum Sum Subarray of Size K

## Problem
Given an integer array `nums` and an integer `k`, find the maximum sum of any contiguous subarray of size exactly `k`.

Example:

Input:
- `nums = [2, 1, 5, 1, 3, 2]`
- `k = 3`

Output:
- `9`

Explanation: The subarray `[5, 1, 3]` has the maximum sum: `5 + 1 + 3 = 9`.

---

# 1. Brute Force Approach

## Intuition
Check every possible subarray of size `k` and calculate its sum. Keep track of the maximum sum.

## Algorithm
1. Initialize `maxSum` with `Integer.MIN_VALUE`.
2. Start a loop from index `0` to `n-k`.
3. For every starting index, calculate the sum of the next `k` elements.
4. Update `maxSum` if the current sum is greater.
5. Return `maxSum`.

## Code (Java)

    class Solution {
        public int maxSum(int[] nums, int k) {
            int n = nums.length;
            int maxSum = Integer.MIN_VALUE;

            for (int i = 0; i <= n - k; i++) {
                int sum = 0;

                for (int j = i; j < i + k; j++) {
                    sum += nums[j];
                }

                maxSum = Math.max(maxSum, sum);
            }

            return maxSum;
        }
    }

## Complexity
- **Time:** O(n * k) — for every starting index, we calculate a sum of `k` elements.
- **Space:** O(1) — only a few variables are used.

---

# 2. Optimal Approach – Sliding Window

## Intuition
Instead of calculating the entire sum again for every subarray, reuse the previous window's sum.

When we move the window one position to the right:
- Remove the element leaving the window.
- Add the new element entering the window.

This reduces repeated calculations.

## Algorithm
1. Calculate the sum of the first `k` elements.
2. Initialize `maxSum` with this window sum.
3. Start traversing from index `k`.
4. For each new element:
   - Add the new element to the window sum.
   - Subtract the element at `i-k`.
   - Update `maxSum`.
5. Return `maxSum`.

## Code (Java)

    class Solution {
        public int maxSum(int[] nums, int k) {
            int n = nums.length;

            int windowSum = 0;

            // Calculate the first window
            for (int i = 0; i < k; i++) {
                windowSum += nums[i];
            }

            int maxSum = windowSum;

            // Slide the window
            for (int i = k; i < n; i++) {
                windowSum += nums[i];
                windowSum -= nums[i - k];

                maxSum = Math.max(maxSum, windowSum);
            }

            return maxSum;
        }
    }

## Complexity
- **Time:** O(n) — each element is added and removed at most once.
- **Space:** O(1) — no additional data structure is used.

---

# 3. Complexity Comparison

| Approach | Time | Space |
|---|---|---|
| Brute Force | O(n * k) | O(1) |
| Sliding Window | O(n) | O(1) |

---

# 4. Pattern Recognition

Look for these clues in a problem:

- The subarray must be **contiguous**.
- The window size is **fixed at k**.
- We need a maximum or minimum sum.

These are strong indicators of the **Fixed Size Sliding Window** pattern.

**Remember:**

For a fixed-size sliding window:

    windowSum = windowSum + incomingElement - outgoingElement

Instead of recalculating the sum of every window, update the previous window's sum.
