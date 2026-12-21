# Longest Substring Without Repeating Characters

## Problem Statement

Given a string `s`, find the length of the longest substring without repeating characters.

A substring is a contiguous sequence of characters within a string.

The substring must contain only unique characters.

**Example 1:**
- Input: `s = "abcabcbb"`
- Output: `3`
- Explanation: The longest substring is `"abc"`.

**Example 2:**
- Input: `s = "bbbbb"`
- Output: `1`
- Explanation: The longest substring is `"b"`.

**Example 3:**
- Input: `s = "pwwkew"`
- Output: `3`
- Explanation: The longest substring is `"wke"`.

---

## 1. Brute Force Approach

### Intuition

We can generate every possible substring and check whether it contains duplicate characters.

If a substring contains only unique characters, calculate its length and update the maximum length.

After checking all substrings, return the maximum length.

### Algorithm

1. Initialize `maxLength = 0`.
2. Use two nested loops to generate all possible substrings.
3. For each substring, use a HashSet to check for duplicate characters.
4. If a duplicate is found, stop checking that substring.
5. If all characters are unique, update `maxLength`.
6. Return the maximum length.

### Code (Java)

    class Solution {
        public int lengthOfLongestSubstring(String s) {

            int maxLength = 0;
            int n = s.length();

            for (int i = 0; i < n; i++) {

                Set<Character> set = new HashSet<>();

                for (int j = i; j < n; j++) {

                    char ch = s.charAt(j);

                    if (set.contains(ch)) {
                        break;
                    }

                    set.add(ch);

                    maxLength = Math.max(maxLength, j - i + 1);
                }
            }

            return maxLength;
        }
    }

### Complexity Analysis

- **Time Complexity:** O(n²)
  - Two nested loops can visit O(n²) substrings.
  - HashSet insertion and lookup take O(1) on average.
- **Space Complexity:** O(min(n, k))
  - HashSet stores unique characters.
  - `k` is the size of the character set.

---

## 2. Optimal Approach (Sliding Window + HashSet)

### Intuition

Instead of checking every substring separately, we can use a sliding window.

Maintain a window containing only unique characters.

Use two pointers:

- `left` represents the starting position.
- `right` represents the ending position.

A HashSet keeps track of characters currently inside the window.

As we move `right`:

1. If the character is not present, add it to the HashSet.
2. If the character is already present, remove characters from the left until the duplicate is removed.
3. Calculate the current window length.
4. Update the maximum length.

The window always contains unique characters.

### Algorithm

1. Initialize `left = 0` and `maxLength = 0`.
2. Create an empty HashSet.
3. Traverse the string using `right`.
4. If the current character already exists in the HashSet:
   - Remove `s.charAt(left)` from the set.
   - Increment `left`.
   - Repeat until the duplicate is removed.
5. Add the current character to the set.
6. Calculate the window length using `right - left + 1`.
7. Update `maxLength`.
8. Return the maximum length.

### Code (Java)

    class Solution {
        public int lengthOfLongestSubstring(String s) {

            Set<Character> set = new HashSet<>();

            int left = 0;
            int maxLength = 0;

            for (int right = 0; right < s.length(); right++) {

                char ch = s.charAt(right);

                while (set.contains(ch)) {
                    set.remove(s.charAt(left));
                    left++;
                }

                set.add(ch);

                maxLength = Math.max(maxLength, right - left + 1);
            }

            return maxLength;
        }
    }

### Complexity Analysis

- **Time Complexity:** O(n)
  - The right pointer traverses the string once.
  - The left pointer also moves forward at most n times.
  - HashSet insertion, removal and lookup take O(1) on average.
- **Space Complexity:** O(min(n, k))
  - HashSet stores unique characters in the current window.
  - `k` is the size of the character set.

---

## Comparison

| Approach | Time Complexity | Space Complexity |
|---|---|---|
| Brute Force | O(n²) | O(min(n, k)) |
| Sliding Window + HashSet | O(n) | O(min(n, k)) |

**Optimal Approach:** Sliding Window + HashSet.

---

## Important Interview Concepts

### 1. How to recognize this pattern?

Look for these clues:

- Longest substring.
- Without repeating characters.
- Continuous sequence.
- Maintain a condition while expanding or shrinking a window.

These clues suggest **Variable-Size Sliding Window**.

### 2. Important Java expressions

**Check duplicate:**

    set.contains(ch)

**Remove the leftmost character:**

    set.remove(s.charAt(left));

**Calculate window length:**

    right - left + 1

**Update maximum length:**

    maxLength = Math.max(maxLength, right - left + 1);

### 3. Remember the difference

- Fixed-size Sliding Window: Window size stays constant.
- Variable-size Sliding Window: Window expands and shrinks depending on a condition.

This problem uses a **Variable-Size Sliding Window**.
