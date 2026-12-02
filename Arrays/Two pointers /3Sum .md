# LeetCode 15: 3Sum

## Problem
Given an integer array `nums`, return all unique triplets `[nums[i], nums[j], nums[k]]` such that:

- `i != j`, `i != k`, and `j != k`.
- `nums[i] + nums[j] + nums[k] == 0`.
- The result must not contain duplicate triplets.

---

## 1. Brute Force Approach

### Intuition

We need to find three different elements whose sum is zero.

The simplest approach is to use three nested loops to generate every possible combination of three elements.

Whenever their sum is zero:
1. Store the three elements in a list.
2. Sort the triplet so that the same combination always has the same order.
3. Use a `HashSet` to avoid duplicate triplets.

### Algorithm

1. Create a `HashSet` to store unique triplets.
2. Use three nested loops with indices `i`, `j`, and `k`.
3. Ensure `i < j < k` to avoid reusing elements.
4. Check whether their sum is zero.
5. If valid:
   - Create a list containing the three elements.
   - Sort the list.
   - Add it to the set.
6. Return the set as a list.

### Code (Java)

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

### Complexity

- **Time:** O(n³) — three nested loops. Sorting a triplet takes constant time because it contains only three elements.
- **Space:** O(n³) in the worst case for storing unique triplets.

---

## 2. Optimal Approach: Sorting + Two Pointers

### Intuition

The brute-force solution checks every possible triplet, which takes O(n³) time.

We can optimize it using sorting and two pointers.

First, sort the array.

Then fix one element `nums[i]` and find two other elements whose sum equals `-nums[i]`.

Use two pointers:
- `left = i + 1`
- `right = n - 1`

Calculate:

    sum = nums[i] + nums[left] + nums[right]

Since the array is sorted:

- If `sum == 0`: We found a valid triplet. Store it and move both pointers.
- If `sum < 0`: The sum is too small. Move `left` forward to increase it.
- If `sum > 0`: The sum is too large. Move `right` backward to decrease it.

We also skip duplicate values to ensure that each triplet appears only once.

### Algorithm

1. Sort the array.
2. Iterate through the array using index `i`.
3. Skip duplicate values of `nums[i]`.
4. Initialize:
   - `left = i + 1`
   - `right = n - 1`
5. While `left < right`:
   - Calculate the sum of the three elements.
   - If sum is zero:
     - Add the triplet to the result.
     - Move both pointers.
     - Skip duplicate left and right values.
   - If sum is less than zero, increment `left`.
   - If sum is greater than zero, decrement `right`.
6. Return the result.

### Code (Java)

    class Solution {
        public List<List<Integer>> threeSum(int[] nums) {

            List<List<Integer>> result = new ArrayList<>();

            Arrays.sort(nums);

            int n = nums.length;

            for (int i = 0; i < n - 2; i++) {

                // Skip duplicate first elements
                if (i > 0 && nums[i] == nums[i - 1]) {
                    continue;
                }

                int left = i + 1;
                int right = n - 1;

                while (left < right) {

                    int sum = nums[i] + nums[left] + nums[right];

                    if (sum == 0) {

                        result.add(Arrays.asList(
                            nums[i],
                            nums[left],
                            nums[right]
                        ));

                        left++;
                        right--;

                        // Skip duplicate left values
                        while (left < right &&
                               nums[left] == nums[left - 1]) {
                            left++;
                        }

                        // Skip duplicate right values
                        while (left < right &&
                               nums[right] == nums[right + 1]) {
                            right--;
                        }

                    } else if (sum < 0) {

                        left++;

                    } else {

                        right--;
                    }
                }
            }

            return result;
        }
    }

### Complexity

- **Time:** O(n²)
  - Sorting: O(n log n).
  - Outer loop: O(n).
  - Two-pointer traversal: O(n) for each iteration.
- **Space:** O(1) auxiliary space, excluding sorting implementation and output storage.

---

## 3. Complexity Comparison

| Approach | Time Complexity | Auxiliary Space |
|---|---|---|
| Brute Force | O(n³) | O(n³) for HashSet |
| Sorting + Two Pointers | O(n²) | O(1), excluding sorting and output |

---

## 4. Key Takeaways

- Three nested loops are the natural brute-force approach for triplet problems.
- Sorting helps us use two pointers efficiently.
- If the sum is too small, move the left pointer.
- If the sum is too large, move the right pointer.
- Skip duplicates at all three positions to avoid repeated triplets.
- The two-pointer approach reduces the time complexity from O(n³) to O(n²).

**Recommended interview approach:** Sorting + Two Pointers.

**Pattern:** Sorting + Two Pointers for finding unique pairs or triplets that satisfy a target sum.
