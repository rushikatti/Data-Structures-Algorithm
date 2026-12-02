# LeetCode 15: 3Sum

## Problem

Given an integer array `nums`, return all unique triplets `[nums[i], nums[j], nums[k]]` such that:

- `i != j`, `i != k`, and `j != k`.
- `nums[i] + nums[j] + nums[k] == 0`.

The solution must not contain duplicate triplets.

---

## 1. Brute Force Approach

### Idea

Use three nested loops to generate every possible triplet.

For each triplet:
1. Check whether the sum is zero.
2. Sort the three elements to get a consistent order.
3. Store the triplet in a `HashSet` to avoid duplicates.

### Code (Java)

```java
class Solution {
    public List<List<Integer>> threeSum(int[] nums) {

        Set<List<Integer>> set = new HashSet<>();

        int n = nums.length;

        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < n; j++) {
                for (int k = j + 1; k < n; k++) {

                    if ((long) nums[i] + nums[j] + nums[k] == 0) {

                        List<Integer> triplet = new ArrayList<>();

                        triplet.add(nums[i]);
                        triplet.add(nums[j]);
                        triplet.add(nums[k]);

                        Collections.sort(triplet);

                        set.add(triplet);
                    }
                }
            }
        }

        return new ArrayList<>(set);
    }
}
