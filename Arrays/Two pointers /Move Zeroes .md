# LeetCode 283: Move Zeroes

## Problem

Given an integer array `nums`, move all `0`s to the end of the array while maintaining the relative order of the non-zero elements.

The operation must be performed in-place without making a copy of the array.

---

## 1. Brute Force Approach: Extra Array

### Intuition

Create a temporary array and first store all non-zero elements in their original order.

The remaining positions will automatically be filled with zeros.

Finally, copy the temporary array back into the original array.

### Algorithm

1. Create a temporary array of the same size.
2. Traverse the original array.
3. Store all non-zero elements in the temporary array.
4. The remaining positions are already initialized to zero.
5. Copy the temporary array into the original array.

### Code (Java)

    class Solution {
        public void moveZeroes(int[] nums) {

            int n = nums.length;
            int[] temp = new int[n];

            int index = 0;

            for (int i = 0; i < n; i++) {
                if (nums[i] != 0) {
                    temp[index++] = nums[i];
                }
            }

            for (int i = 0; i < n; i++) {
                nums[i] = temp[i];
            }
        }
    }

### Complexity

- **Time:** O(n) — two traversals of the array.
- **Space:** O(n) — temporary array.

---

## 2. Better Approach: Two Pointers + Swapping

### Intuition

We can solve the problem without using an extra array.

Use two pointers:

- `i` traverses the array.
- `j` keeps track of the position where the next non-zero element should be placed.

Whenever we find a non-zero element, swap it with the element at position `j`, then increment `j`.

This moves all non-zero elements to the beginning while maintaining their relative order.

### Algorithm

1. Initialize `j = 0`.
2. Traverse the array using `i`.
3. If `nums[i] != 0`:
   - Swap `nums[i]` and `nums[j]`.
   - Increment `j`.
4. Continue until the array is traversed.

### Code (Java)

    class Solution {
        public void moveZeroes(int[] nums) {

            int j = 0;

            for (int i = 0; i < nums.length; i++) {

                if (nums[i] != 0) {

                    int temp = nums[i];
                    nums[i] = nums[j];
                    nums[j] = temp;

                    j++;
                }
            }
        }
    }

### Complexity

- **Time:** O(n) — one traversal.
- **Space:** O(1) — in-place swapping.

---

## 3. Optimal Approach: Two Pointers (Avoid Unnecessary Swaps)

### Intuition

The previous approach performs a swap whenever it finds a non-zero element.

But when `i == j`, the element is already in its correct position. Swapping it with itself is unnecessary.

We can optimize this by:
- Moving non-zero elements forward.
- Swapping only when `i != j`.

### Algorithm

1. Initialize `j = 0`.
2. Traverse the array using `i`.
3. If `nums[i]` is non-zero:
   - If `i != j`, swap `nums[i]` and `nums[j]`.
   - Increment `j`.
4. All remaining positions will contain zeros.

### Code (Java)

    class Solution {
        public void moveZeroes(int[] nums) {

            int j = 0;

            for (int i = 0; i < nums.length; i++) {

                if (nums[i] != 0) {

                    if (i != j) {
                        int temp = nums[i];
                        nums[i] = nums[j];
                        nums[j] = temp;
                    }

                    j++;
                }
            }
        }
    }

### Complexity

- **Time:** O(n) — one traversal.
- **Space:** O(1) — in-place modification.

---

## 4. Complexity Comparison

| Approach | Time | Space |
|---|---|---|
| Extra Array | O(n) | O(n) |
| Two Pointers + Swapping | O(n) | O(1) |
| Optimized Two Pointers | O(n) | O(1) |

---

## 5. Key Takeaways

- Use an extra array when additional space is allowed.
- Use two pointers to solve the problem in-place.
- `i` traverses the array, while `j` tracks the next position for a non-zero element.
- Relative order is maintained because non-zero elements are processed from left to right.
- Avoid unnecessary swaps when `i == j`.

**Recommended interview approach:** Optimized Two Pointers — O(n) time and O(1) space.

**Pattern:** Two Pointers — In-place Array Modification.
