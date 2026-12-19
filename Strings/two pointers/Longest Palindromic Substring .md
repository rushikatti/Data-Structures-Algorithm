# Longest Palindromic Substring

## Problem Statement

Given a string `s`, return the longest palindromic substring in `s`.

A palindrome is a string that reads the same forward and backward.

A substring is a contiguous sequence of characters within a string.

**Example 1:**
- Input: `s = "babad"`
- Output: `"bab"`
- Explanation: `"aba"` is also a valid answer.

**Example 2:**
- Input: `s = "cbbd"`
- Output: `"bb"`

**Example 3:**
- Input: `s = "a"`
- Output: `"a"`

---

## 1. Brute Force Approach

### Intuition

We can generate every possible substring and check whether it is a palindrome.

Whenever we find a palindrome longer than our current answer, update the longest palindrome.

At the end, return the longest palindrome found.

### Algorithm

1. Initialize `start = 0` and `maxLength = 1`.
2. Use two nested loops to generate every possible substring.
3. For each substring, check whether it is a palindrome.
4. If it is a palindrome and its length is greater than `maxLength`:
   - Update `start`.
   - Update `maxLength`.
5. Return the longest substring using `substring()`.

### Code (Java)

    class Solution {

        public String longestPalindrome(String s) {

            int n = s.length();
            int start = 0;
            int maxLength = 0;

            for (int i = 0; i < n; i++) {

                for (int j = i; j < n; j++) {

                    if (isPalindrome(s, i, j)) {

                        int length = j - i + 1;

                        if (length > maxLength) {
                            start = i;
                            maxLength = length;
                        }
                    }
                }
            }

            return s.substring(start, start + maxLength);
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
- **Space Complexity:** O(1) auxiliary space.
  - Only pointers and variables are used.
  - The returned substring is not counted as auxiliary working space.

---

## 2. Optimal Approach (Expand Around Center)

### Intuition

Every palindrome has a center.

For example:

- `"aba"` has one center: `'b'`.
- `"abba"` has two centers: between the two `'b'` characters.

Instead of generating every substring, we can expand outward from each possible center.

There are two possible centers:

1. **Odd-length palindrome:** One character is the center.
2. **Even-length palindrome:** Two adjacent characters form the center.

For every center, expand left and right as long as the characters match.

Whenever we find a longer palindrome, update its starting position and length.

### Algorithm

1. Initialize `start = 0` and `maxLength = 0`.
2. Traverse every character in the string.
3. Expand around the current index for odd-length palindromes.
4. Expand around the current index and the next index for even-length palindromes.
5. During expansion:
   - Compare characters at `left` and `right`.
   - If they match, expand outward.
   - If they don't match, stop.
6. Calculate the palindrome length.
7. Update the longest palindrome if necessary.
8. Return the longest substring.

### Code (Java)

    class Solution {

        public String longestPalindrome(String s) {

            int start = 0;
            int maxLength = 0;

            for (int i = 0; i < s.length(); i++) {

                int odd = expand(s, i, i);
                int even = expand(s, i, i + 1);

                int length = Math.max(odd, even);

                if (length > maxLength) {

                    maxLength = length;
                    start = i - (length - 1) / 2;
                }
            }

            return s.substring(start, start + maxLength);
        }

        private int expand(String s, int left, int right) {

            while (left >= 0 &&
                   right < s.length() &&
                   s.charAt(left) == s.charAt(right)) {

                left--;
                right++;
            }

            return right - left - 1;
        }
    }

### Complexity Analysis

- **Time Complexity:** O(n²)
  - We consider each character as a possible center.
  - Expanding around each center can take O(n).
- **Space Complexity:** O(1)
  - Only pointers and variables are used.
  - No additional data structures are required.

---

## Comparison

| Approach | Time Complexity | Space Complexity |
|---|---|---|
| Brute Force | O(n³) | O(1) |
| Expand Around Center | O(n²) | O(1) |

**Optimal Approach:** Expand Around Center.

It avoids generating every substring and checks palindromes by expanding from their possible centers.

---

## Important Interview Concepts

1. A palindrome can have an odd or even length.
2. Odd palindrome: `expand(s, i, i)`.
3. Even palindrome: `expand(s, i, i + 1)`.
4. The palindrome length after expansion is `right - left - 1` because the pointers move one position beyond the valid palindrome when the loop stops.
