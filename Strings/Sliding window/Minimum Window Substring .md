# Minimum Window Substring

## Problem Statement

Given two strings `s` and `t`, return the minimum window substring of `s` such that every character in `t` (including duplicates) is included in the window.

If no such substring exists, return an empty string `""`.

**Example 1:**
- Input: `s = "ADOBECODEBANC"`, `t = "ABC"`
- Output: `"BANC"`
- Explanation: `"BANC"` is the smallest substring containing A, B and C.

**Example 2:**
- Input: `s = "a"`, `t = "a"`
- Output: `"a"`

**Example 3:**
- Input: `s = "a"`, `t = "aa"`
- Output: `""`
- Explanation: The window does not contain two occurrences of `'a'`.

---

## 1. Brute Force Approach

### Intuition

We can generate every possible substring of `s` and check whether it contains all characters of `t` with the required frequencies.

For every valid substring, calculate its length and update the minimum length.

At the end, return the smallest valid substring.

### Algorithm

1. Initialize `minLength = Integer.MAX_VALUE` and `start = 0`.
2. Generate every possible substring using two nested loops.
3. For each substring, create a frequency array.
4. Check whether the substring contains all characters of `t` with the required frequencies.
5. If valid:
   - Calculate its length.
   - Update `minLength` and `start` if it is smaller.
6. If no valid substring is found, return `""`.
7. Otherwise, return the minimum window.

### Code (Java)

    class Solution {
        public String minWindow(String s, String t) {

            int n = s.length();
            int m = t.length();

            if (m > n) {
                return "";
            }

            int minLength = Integer.MAX_VALUE;
            int start = 0;

            for (int i = 0; i < n; i++) {

                int[] count = new int[128];

                for (int j = 0; j < m; j++) {
                    count[t.charAt(j)]++;
                }

                for (int j = i; j < n; j++) {

                    count[s.charAt(j)]--;

                    if (containsAll(count)) {

                        int length = j - i + 1;

                        if (length < minLength) {
                            minLength = length;
                            start = i;
                        }

                        break;
                    }
                }
            }

            if (minLength == Integer.MAX_VALUE) {
                return "";
            }

            return s.substring(start, start + minLength);
        }

        private boolean containsAll(int[] count) {

            for (int i = 0; i < 128; i++) {

                if (count[i] > 0) {
                    return false;
                }
            }

            return true;
        }
    }

### Complexity Analysis

- **Time Complexity:** O(n²)
  - Two nested loops generate substrings.
  - Checking the frequency array takes O(128), which is constant.
- **Space Complexity:** O(1)
  - A fixed-size frequency array of 128 characters is used.

---

## 2. Optimal Approach (Variable-Size Sliding Window)

### Intuition

Instead of checking every substring separately, we can use a variable-size sliding window.

We need a window that contains all characters of `t`, including duplicates.

Use two pointers:

- `left` represents the starting position.
- `right` represents the ending position.

Maintain a frequency array to track the characters required from `t`.

Also maintain a variable called `required`, which represents the number of characters from `t` that are still missing.

Initially:

    required = t.length()

As we expand the window using `right`:

1. If the incoming character is required, decrease `required`.
2. Decrease its frequency in the array.

When `required == 0`, the current window contains all required characters.

Now shrink the window from the left:

1. Update the minimum window if the current one is smaller.
2. Remove the leftmost character.
3. If removing it makes a required character missing, increase `required`.
4. Continue expanding and shrinking until the entire string is processed.

### Algorithm

1. Create a frequency array of size 128.
2. Store the character frequencies of `t`.
3. Initialize:
   - `left = 0`
   - `required = t.length()`
   - `minLength = Integer.MAX_VALUE`
   - `start = 0`
4. Expand the window using the `right` pointer.
5. Decrease the frequency of the incoming character.
6. If its frequency was positive before decreasing, decrease `required`.
7. When `required == 0`:
   - Update the minimum window.
   - Shrink the window from the left.
   - If a required character becomes missing, increase `required`.
8. Continue until `right` reaches the end.
9. Return the minimum substring, or `""` if no valid window exists.

### Code (Java)

    class Solution {
        public String minWindow(String s, String t) {

            int[] count = new int[128];

            for (int i = 0; i < t.length(); i++) {
                count[t.charAt(i)]++;
            }

            int left = 0;
            int required = t.length();

            int minLength = Integer.MAX_VALUE;
            int start = 0;

            for (int right = 0; right < s.length(); right++) {

                char ch = s.charAt(right);

                if (count[ch] > 0) {
                    required--;
                }

                count[ch]--;

                while (required == 0) {

                    int length = right - left + 1;

                    if (length < minLength) {
                        minLength = length;
                        start = left;
                    }

                    char leftChar = s.charAt(left);

                    count[leftChar]++;

                    if (count[leftChar] > 0) {
                        required++;
                    }

                    left++;
                }
            }

            if (minLength == Integer.MAX_VALUE) {
                return "";
            }

            return s.substring(start, start + minLength);
        }
    }

### Complexity Analysis

- **Time Complexity:** O(n + m)
  - Building the frequency array takes O(m).
  - The right pointer traverses the string once.
  - The left pointer also moves forward at most n times.
  - Each character is processed at most twice.
- **Space Complexity:** O(1)
  - A fixed-size frequency array of 128 characters is used.

---

## Comparison

| Approach | Time Complexity | Space Complexity |
|---|---|---|
| Brute Force | O(n²) | O(1) |
| Sliding Window | O(n + m) | O(1) |

**Optimal Approach:** Variable-Size Sliding Window + Frequency Array.

---

## Important Interview Concepts

### 1. How to recognize this pattern?

Look for these clues:

- Minimum substring.
- Contains all characters of another string.
- Character frequencies matter.
- Need the smallest valid window.

These clues suggest **Variable-Size Sliding Window + Frequency Counting**.

### 2. Understand the difference between fixed and variable windows

| Problem | Sliding Window |
|---|---|
| Find All Anagrams | Fixed Size |
| Permutation in String | Fixed Size |
| Longest Substring Without Repeating Characters | Variable Size |
| Minimum Window Substring | Variable Size |

### 3. Most important logic

**When expanding the window:**

    if (count[ch] > 0) {
        required--;
    }

    count[ch]--;

**When shrinking the window:**

    count[leftChar]++;

    if (count[leftChar] > 0) {
        required++;
    }

Remember:

- Negative frequency means we have extra occurrences of a character.
- Zero means the required frequency is currently satisfied.
- Positive frequency means we are missing occurrences.

### 4. Important observation

Unlike anagram problems, the window does not need to have the same length as `t`.

It can be larger, but it must contain every required character with the correct frequency.

That is why we expand until the window becomes valid and then shrink it to find the minimum.
