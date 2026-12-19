# Valid Palindrome

## Problem Statement

Given a string `s`, determine whether it is a palindrome, considering only alphanumeric characters and ignoring cases.

A palindrome is a string that reads the same forward and backward.

- Ignore spaces and special characters.
- Treat uppercase and lowercase letters as equal.
- Only letters and digits should be considered.

**Example 1:**
- Input: `s = "A man, a plan, a canal: Panama"`
- Output: `true`
- Explanation: `"amanaplanacanalpanama"` is a palindrome.

**Example 2:**
- Input: `s = "race a car"`
- Output: `false`

**Example 3:**
- Input: `s = " "`
- Output: `true`

---

## 1. Brute Force Approach

### Intuition

We can create a new string containing only lowercase alphanumeric characters.

Then reverse this cleaned string and compare it with the original cleaned string.

If both strings are equal, the input is a palindrome.

### Algorithm

1. Create an empty StringBuilder.
2. Traverse the input string.
3. Check whether each character is a letter or digit using `Character.isLetterOrDigit()`.
4. Convert valid characters to lowercase and append them.
5. Reverse the cleaned string.
6. Compare both strings.
7. Return `true` if they are equal; otherwise, return `false`.

### Code (Java)

    class Solution {
        public boolean isPalindrome(String s) {

            StringBuilder clean = new StringBuilder();

            for (int i = 0; i < s.length(); i++) {
                char ch = s.charAt(i);

                if (Character.isLetterOrDigit(ch)) {
                    clean.append(Character.toLowerCase(ch));
                }
            }

            String original = clean.toString();
            String reversed = clean.reverse().toString();

            return original.equals(reversed);
        }
    }

### Complexity Analysis

- **Time Complexity:** O(n)
  - Traversing the string takes O(n).
  - Reversing and comparing take O(n).
- **Space Complexity:** O(n)
  - StringBuilder and reversed string require additional space.

---

## 2. Optimal Approach (Two Pointers)

### Intuition

Instead of creating another string, we can compare characters directly from both ends.

Use two pointers:

- `left` starts at the beginning.
- `right` starts at the end.

Skip all non-alphanumeric characters and compare the remaining characters after converting them to lowercase.

If any pair of characters doesn't match, return `false`.

If both pointers meet or cross without finding a mismatch, return `true`.

### Algorithm

1. Initialize `left = 0` and `right = s.length() - 1`.
2. Run a loop while `left < right`.
3. Skip non-alphanumeric characters from the left.
4. Skip non-alphanumeric characters from the right.
5. Convert both characters to lowercase.
6. If they are not equal, return `false`.
7. Move both pointers towards the center.
8. If all comparisons match, return `true`.

### Code (Java)

    class Solution {
        public boolean isPalindrome(String s) {

            int left = 0;
            int right = s.length() - 1;

            while (left < right) {

                while (left < right &&
                       !Character.isLetterOrDigit(s.charAt(left))) {
                    left++;
                }

                while (left < right &&
                       !Character.isLetterOrDigit(s.charAt(right))) {
                    right--;
                }

                char l = Character.toLowerCase(s.charAt(left));
                char r = Character.toLowerCase(s.charAt(right));

                if (l != r) {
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
  - Each character is visited at most once.
- **Space Complexity:** O(1)
  - Only two pointers and temporary character variables are used.

---

## Comparison

| Approach | Time Complexity | Space Complexity |
|---|---|---|
| Brute Force | O(n) | O(n) |
| Two Pointers | O(n) | O(1) |

**Optimal Approach:** Two Pointers

It checks the palindrome directly without creating an additional string.
