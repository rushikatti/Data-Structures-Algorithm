# Maximum Sum Subarray of Size K
## Problem
Given an array of integers `nums` and a positive integer `k`, find the maximum sum of any contiguous subarray of size `k`.
---
## 1. Brute Force Approach: Nested Loops
### Intuition
Examine every possible contiguous subarray of size `k`.
For each starting index `i`, run an inner loop to compute the sum of the next `k` elements.
Keep track of the maximum sum encountered across all valid starting positions.
### Algorithm
1. Check if the array length `n` is smaller than `k`. If so, return an invalid indicator (e.g., `-1`).
2. Initialize `maxSum = Integer.MIN_VALUE`.
3. Loop `i` from `0` to `n - k`.
4. For each `i`, initialize `currentSum = 0`.
5. Run an inner loop `j` from `i` to `i + k - 1` and accumulate `nums[j]` into `currentSum`.
6. Update `maxSum = Math.max(maxSum, currentSum)`.
7. Return `maxSum`.
### Code (Java)
    class Solution {
        public int maximumSumSubarray(int[] nums, int k) {
            int n = nums.length;
            if (n < k) return -1;
            
            int maxSum = Integer.MIN_VALUE;
            for (int i = 0; i <= n - k; i++) {
                int currentSum = 0;
                for (int j = i; j < i + k; j++) {
                    currentSum += nums[j];
                }
                maxSum = Math.max(maxSum, currentSum);
            }
            return maxSum;
        }
    }
### Complexity
- **Time:** O(n * k) — outer loop runs `(n - k + 1)` times, inner loop runs `k` times.
- **Space:** O(1) — only a few variables for tracking sums.
---
## 2. Better Approach: Prefix Sum Array
### Intuition
The brute-force approach recalculates overlapping elements repeatedly.
We can avoid recomputing sums by precomputing a prefix sum array where `prefix[i]` holds the sum of all elements from index `0` to index `i`.
The sum of any subarray from index `i` to `i + k - 1` can then be retrieved in O(1) time.
### Algorithm
1. Check if `n < k`. If so, return `-1`.
2. Construct a prefix sum array `prefix` of size `n` where:
   - `prefix[0] = nums[0]`
   - `prefix[i] = prefix[i - 1] + nums[i]` for `i >= 1`
3. Initialize `maxSum = prefix[k - 1]` (the sum of the first subarray of size `k`).
4. Loop `i` from `k` to `n - 1`:
   - The sum of subarray ending at `i` is `prefix[i] - prefix[i - k]`.
   - Update `maxSum = Math.max(maxSum, prefix[i] - prefix[i - k])`.
5. Return `maxSum`.
### Code (Java)
    class Solution {
        public int maximumSumSubarray(int[] nums, int k) {
            int n = nums.length;
            if (n < k) return -1;
            
            int[] prefix = new int[n];
            prefix[0] = nums[0];
            for (int i = 1; i < n; i++) {
                prefix[i] = prefix[i - 1] + nums[i];
            }
            
            int maxSum = prefix[k - 1];
            for (int i = k; i < n; i++) {
                int currentSum = prefix[i] - prefix[i - k];
                maxSum = Math.max(maxSum, currentSum);
            }
            return maxSum;
        }
    }
### Complexity
- **Time:** O(n) — one pass to build the prefix array, another pass to evaluate all subarrays.
- **Space:** O(n) — extra array for prefix sums.
---
## 3. Optimal Approach: Sliding Window
### Intuition
Consecutive subarrays of size `k` differ by only two elements:
- The element leaving the window from the left (`nums[i - k]`).
- The element entering the window from the right (`nums[i]`).
Instead of recalculating the entire sum or storing prefix sums, we can maintain a running sum of size `k` in O(1) time per step by adding the incoming element and subtracting the outgoing element.
### Algorithm
1. Check if `n < k`. If so, return `-1`.
2. Calculate the sum of the first `k` elements and store it in `windowSum`.
3. Initialize `maxSum = windowSum`.
4. Slide the window from index `k` to `n - 1`:
   - Add the new element: `windowSum += nums[i]`.
   - Subtract the old element: `windowSum -= nums[i - k]`.
   - Update `maxSum = Math.max(maxSum, windowSum)`.
5. Return `maxSum`.
### Code (Java)
    class Solution {
        public int maximumSumSubarray(int[] nums, int k) {
            int n = nums.length;
            if (n < k) return -1;
            
            int windowSum = 0;
            for (int i = 0; i < k; i++) {
                windowSum += nums[i];
            }
            
            int maxSum = windowSum;
            for (int i = k; i < n; i++) {
                windowSum += nums[i] - nums[i - k];
                maxSum = Math.max(maxSum, windowSum);
            }
            return maxSum;
        }
    }
### Complexity
- **Time:** O(n) — single pass over the array.
- **Space:** O(1) — no extra memory used beyond scalar variables.
---
## 4. Complexity Comparison
| Approach | Time | Space |
|---|---|---|
| Brute Force (Nested Loops) | O(n * k) | O(1) |
| Prefix Sum Array | O(n) | O(n) |
| Sliding Window | O(n) | O(1) |
---
## 5. Key Takeaways
- Brute force performs redundant additions for overlapping elements between adjacent windows.
- Prefix sums optimize range-sum lookups to O(1) time but cost O(n) auxiliary space.
- A fixed-size sliding window achieves O(1) transitions without auxiliary space by using `+ incoming - outgoing`.
- Always handle edge cases where `k > n` or `k <= 0`.
**Recommended interview approach:** Sliding Window — O(n) time and O(1) space.
**Pattern:** Sliding Window (Fixed Size).
