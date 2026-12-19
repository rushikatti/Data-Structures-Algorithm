# Reverse a String

## Problem Statement

Given a character array `s`, reverse the array in-place.

You must modify the input array without creating another array.

**Example 1:**
- Input: `s = ['h','e','l','l','o']`
- Output: `['o','l','l','e','h']`

**Example 2:**
- Input: `s = ['H','a','n','n','a','h']`
- Output: `['h','a','n','n','a','H']`

---

## 1. Brute Force Approach

### Intuition

We can traverse the original character array from right to left and store each character in a new array.

After collecting all characters in reverse order, copy them back into the original array.

### Algorithm

1. Create a new character array of the same length.
2. Traverse the original array from the last index to the first.
3. Copy each character into the new array.
4. Copy the reversed characters back into the original array.

### Code (Java)

    class Solution {
        public void reverseString(char[] s) {

            int n = s.length;
            char[] temp = new char[n];

            int index = 0;

            for (int i = n - 1; i >= 0; i--) {
                temp[index++] = s[i];
            }

            for (int i = 0; i < n; i++) {
                s[i] = temp[i];
            }
        }
    }

### Complexity Analysis

- **Time Complexity:** O(n)
  - First loop takes O(n).
  - Second loop takes O(n).
- **Space Complexity:** O(n)
  - Extra character array of size n.

---

## 2. Optimal Approach (Two Pointers)

### Intuition

Instead of creating another array, we can reverse the string by swapping characters from opposite ends.

Use two pointers:

- `left` starts at index 0.
- `right` starts at the last index.

Swap the characters at these positions and move both pointers towards the center.

Continue until `left` becomes greater than or equal to `right`.

### Algorithm

1. Initialize `left = 0`.
2. Initialize `right = s.length - 1`.
3. Run a loop while `left < right`.
4. Swap `s[left]` and `s[right]`.
5. Increment `left` and decrement `right`.
6. Return the modified array.

### Code (Java)

    class Solution {
        public void reverseString(char[] s) {

            int left = 0;
            int right = s.length - 1;

            while (left < right) {

                char temp = s[left];
                s[left] = s[right];
                s[right] = temp;

                left++;
                right--;
            }
        }
    }

### Complexity Analysis

- **Time Complexity:** O(n)
  - Each character is visited at most once.
  - There are approximately n/2 swaps.
- **Space Complexity:** O(1)
  - Reversing happens in-place.
  - No additional array is created.

---

## Comparison

| Approach | Time Complexity | Space Complexity |
|---|---|---|
| Brute Force | O(n) | O(n) |
| Two Pointers | O(n) | O(1) |

**Optimal Approach:** Two Pointers

It achieves linear time complexity with constant extra space.
