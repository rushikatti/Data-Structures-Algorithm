# Valid Palindrome II

## Problem Statement

Given a string `s`, return `true` if the string can be a palindrome after deleting **at most one character**.

Otherwise, return `false`.

A palindrome is a string that reads the same forward and backward.

**Example 1:**
- Input: `s = "aba"`
- Output: `true`
- Explanation: The string is already a palindrome.

**Example 2:**
- Input: `s = "abca"`
- Output: `true`
- Explanation: Delete `'c'` to get `"aba"`.

**Example 3:**
- Input: `s = "abc"`
- Output: `false`
- Explanation: Deleting one character cannot make it a palindrome.

---

## 1. Brute Force Approach

### Intuition

We can try deleting each character one by one and check whether the remaining string is a palindrome.

If deleting even one character produces a palindrome, return `true`.

If none of the deletions work, return `false`.

We also need to check whether the original string is already a palindrome.

### Algorithm

1. Check whether the original string is a palindrome.
2. If yes, return `true`.
3. Iterate through every character in the string.
4. Create a new string by removing the current character.
5. Check whether the new string is a palindrome.
6. If any resulting string is a palindrome, return `true`.
7. Otherwise, return `false`.

### Code (Java)

    class Solution {

        public boolean validPalindrome(String s) {

            if (isPalindrome(s)) {
                return true;
            }

            for (int i = 0; i < s.length(); i++) {

                StringBuilder temp = new StringBuilder(s);
                temp.deleteCharAt(i);

                if (isPalindrome(temp.toString())) {
                    return true;
                }
            }

            return false;
        }

        private boolean isPalindrome(String s) {

            int left = 0;
            int right = s.length() - 1;

            while (left < right) {

                if (s.charAt(left) != s.charAt(right)) {
                    return false;
                }

                left++;
                right--;
            }

            return true;
        }
    }

### Complexity Analysis

- **Time Complexity:** O(n²)
  - We try deleting each character: O(n).
  - Each deletion and palindrome check takes O(n).
- **Space Complexity:** O(n)
  - A temporary StringBuilder is created for each deletion.

---

## 2. Optimal Approach (Two Pointers)

### Intuition

We can solve this problem using two pointers without creating additional strings.

Start comparing characters from both ends.

- `left` starts at index 0.
- `right` starts at the last index.

If both characters match, move towards the center.

If they don't match, we have two choices:

1. Delete the character at `left`.
2. Delete the character at `right`.

Since we are allowed to delete only one character, we check whether either remaining substring is a palindrome.

If either option works, return `true`.

### Algorithm

1. Initialize `left = 0` and `right = s.length() - 1`.
2. Run a loop while `left < right`.
3. If both characters match:
   - Increment `left`.
   - Decrement `right`.
4. If characters don't match:
   - Check whether the substring from `left + 1` to `right` is a palindrome.
   - Check whether the substring from `left` to `right - 1` is a palindrome.
5. Return `true` if either check succeeds.
6. If no mismatch is found, return `true`.

### Code (Java)

    class Solution {

        public boolean validPalindrome(String s) {

            int left = 0;
            int right = s.length() - 1;

            while (left < right) {

                if (s.charAt(left) != s.charAt(right)) {

                    return isPalindrome(s, left + 1, right) ||
                           isPalindrome(s, left, right - 1);
                }

                left++;
                right--;
            }

            return true;
        }

        private boolean isPalindrome(String s, int left, int right) {

            while (left < right) {

                if (s.charAt(left) != s.charAt(right)) {
                    return false;
                }

                left++;
                right--;
            }

            return true;
        }
    }

### Complexity Analysis

- **Time Complexity:** O(n)
  - The initial two-pointer traversal takes O(n).
  - At most two additional palindrome checks are performed.
  - Each check takes O(n).
  - Overall complexity remains O(n).
- **Space Complexity:** O(1)
  - No additional strings or arrays are created.

---

## Comparison

| Approach | Time Complexity | Space Complexity |
|---|---|---|
| Brute Force | O(n²) | O(n) |
| Two Pointers | O(n) | O(1) |

**Optimal Approach:** Two Pointers.

### Important Interview Concept

The key observation is that we don't need to try deleting every character.

The moment we find the first mismatch, only two possibilities matter:

- Skip the left character.
- Skip the right character.

If either remaining substring is a palindrome, the answer is `true`.
