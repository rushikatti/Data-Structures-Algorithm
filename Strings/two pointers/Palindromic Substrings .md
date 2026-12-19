# Palindromic Substrings

## Problem Statement

Given a string `s`, return the number of palindromic substrings in it.

A palindrome is a string that reads the same forward and backward.

A substring is a contiguous sequence of characters within a string.

**Important:** Different starting or ending positions count as different substrings, even if they contain the same characters.

**Example 1:**
- Input: `s = "abc"`
- Output: `3`
- Explanation: `"a"`, `"b"`, `"c"`.

**Example 2:**
- Input: `s = "aaa"`
- Output: `6`
- Explanation: `"a"`, `"a"`, `"a"`, `"aa"`, `"aa"`, `"aaa"`.

---

## 1. Brute Force Approach

### Intuition

We can generate every possible substring and check whether it is a palindrome.

Every time we find a palindrome, increment the count.

After checking all possible substrings, return the total count.

### Algorithm

1. Initialize `count = 0`.
2. Use two nested loops to generate every possible substring.
3. For each substring, check whether it is a palindrome.
4. If it is a palindrome, increment `count`.
5. Return the total count.

### Code (Java)

    class Solution {

        public int countSubstrings(String s) {

            int n = s.length();
            int count = 0;

            for (int i = 0; i < n; i++) {

                for (int j = i; j < n; j++) {

                    if (isPalindrome(s, i, j)) {
                        count++;
                    }
                }
            }

            return count;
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

- **Time Complexity:** O(n³)
  - Two nested loops generate O(n²) substrings.
  - Checking each substring takes O(n).
- **Space Complexity:** O(1)
  - Only variables and pointers are used.
  - No additional data structures are created.

---

## 2. Optimal Approach (Expand Around Center)

### Intuition

Every palindrome has a center.

There are two types of palindromes:

1. **Odd length:** A single character is the center. Example: `"aba"`.
2. **Even length:** Two adjacent characters form the center. Example: `"abba"`.

Instead of generating every substring, we can expand outward from every possible center.

Whenever the characters on both sides match, we have found a palindrome, so increment the count.

Continue expanding until the characters don't match or we reach the boundaries of the string.

### Algorithm

1. Initialize `count = 0`.
2. Traverse every index in the string.
3. Expand around the current index for odd-length palindromes.
4. Expand around the current index and the next index for even-length palindromes.
5. During expansion:
   - Check whether both pointers are within the string.
   - Compare the characters.
   - If they match, increment the count.
   - Move the left pointer backward and the right pointer forward.
6. Return the total count.

### Code (Java)

    class Solution {

        public int countSubstrings(String s) {

            int count = 0;

            for (int i = 0; i < s.length(); i++) {

                count += expand(s, i, i);

                count += expand(s, i, i + 1);
            }

            return count;
        }

        private int expand(String s, int left, int right) {

            int count = 0;

            while (left >= 0 &&
                   right < s.length() &&
                   s.charAt(left) == s.charAt(right)) {

                count++;

                left--;
                right++;
            }

            return count;
        }
    }

### Complexity Analysis

- **Time Complexity:** O(n²)
  - We consider every index as a possible center.
  - Expanding around each center can take O(n).
- **Space Complexity:** O(1)
  - Only pointers and a few variables are used.

---

## Comparison

| Approach | Time Complexity | Space Complexity |
|---|---|---|
| Brute Force | O(n³) | O(1) |
| Expand Around Center | O(n²) | O(1) |

**Optimal Approach:** Expand Around Center.

It counts palindromes directly without generating or storing every substring.

---

## Important Interview Concepts

- Every single character is a palindrome.
- Odd-length palindromes use `expand(s, i, i)`.
- Even-length palindromes use `expand(s, i, i + 1)`.
- Unlike Longest Palindromic Substring, here we increment the count for every valid expansion instead of tracking the maximum length.

**Remember:**

- Longest Palindromic Substring → Find the maximum length.
- Palindromic Substrings → Count all valid palindromes.
