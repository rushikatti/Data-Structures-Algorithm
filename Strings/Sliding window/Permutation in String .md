# Permutation in String

## Problem Statement

Given two strings `s1` and `s2`, return `true` if `s2` contains a permutation of `s1`.

In other words, check whether any substring of `s2` is an anagram of `s1`.

A permutation means rearranging the characters without changing their frequency.

**Example 1:**
- Input: `s1 = "ab"`, `s2 = "eidbaooo"`
- Output: `true`
- Explanation: `"ba"` is a permutation of `"ab"`.

**Example 2:**
- Input: `s1 = "ab"`, `s2 = "eidboaoo"`
- Output: `false`
- Explanation: No substring of `s2` is a permutation of `"ab"`.

---

## 1. Brute Force Approach

### Intuition

A permutation of `s1` must contain exactly the same characters with the same frequencies.

We can generate every substring of `s2` having the same length as `s1`.

For each substring:

1. Convert it into a character array.
2. Sort the characters.
3. Compare it with the sorted version of `s1`.

If both sorted arrays are equal, a permutation exists.

### Algorithm

1. Get the lengths of both strings.
2. If `s1` is longer than `s2`, return `false`.
3. Convert `s1` into a character array and sort it.
4. Generate every substring of `s2` having length `s1.length()`.
5. Sort each substring.
6. Compare both sorted arrays using `Arrays.equals()`.
7. If they match, return `true`.
8. If no match is found, return `false`.

### Code (Java)

    class Solution {
        public boolean checkInclusion(String s1, String s2) {

            int n = s2.length();
            int m = s1.length();

            if (m > n) {
                return false;
            }

            char[] target = s1.toCharArray();
            Arrays.sort(target);

            for (int i = 0; i <= n - m; i++) {

                String sub = s2.substring(i, i + m);

                char[] arr = sub.toCharArray();
                Arrays.sort(arr);

                if (Arrays.equals(arr, target)) {
                    return true;
                }
            }

            return false;
        }
    }

### Complexity Analysis

- **Time Complexity:** O(n × m log m)
  - We check approximately `n - m + 1` windows.
  - Sorting each window takes O(m log m).
- **Space Complexity:** O(m)
  - Temporary character arrays require O(m) space.

Where:
- `n` = length of `s2`.
- `m` = length of `s1`.

---

## 2. Optimal Approach (Fixed-Size Sliding Window + Frequency Array)

### Intuition

Instead of generating and sorting every substring, we can use a fixed-size sliding window.

The important observation is:

**Two strings are permutations of each other if they have exactly the same character frequencies.**

For example:

    s1 = "abc"

    Window = "bca"

Both contain:

    a → 1
    b → 1
    c → 1

Therefore, they are permutations.

We maintain two frequency arrays:

1. `s1Count` stores the frequency of characters in `s1`.
2. `s2Count` stores the frequency of characters in the current window of `s2`.

The window size is always equal to `s1.length()`.

Whenever the window moves:
- Add the incoming character.
- Remove the outgoing character.
- Compare both frequency arrays.

If both arrays match, return `true`.

### Algorithm

1. Get the lengths of both strings.
2. If `s1` is longer than `s2`, return `false`.
3. Create two frequency arrays of size 26.
4. Fill the first array using characters from `s1`.
5. Fill the second array using the first `m` characters of `s2`.
6. Compare both frequency arrays.
7. If they match, return `true`.
8. Slide the window through the remaining characters:
   - Add the incoming character.
   - Remove the outgoing character.
   - Compare both frequency arrays.
9. If any window matches, return `true`.
10. Otherwise, return `false`.

### Code (Java)

    class Solution {
        public boolean checkInclusion(String s1, String s2) {

            int n = s2.length();
            int m = s1.length();

            if (m > n) {
                return false;
            }

            int[] s1Count = new int[26];
            int[] s2Count = new int[26];

            for (int i = 0; i < m; i++) {

                s1Count[s1.charAt(i) - 'a']++;
                s2Count[s2.charAt(i) - 'a']++;
            }

            if (Arrays.equals(s1Count, s2Count)) {
                return true;
            }

            for (int right = m; right < n; right++) {

                char incoming = s2.charAt(right);
                char outgoing = s2.charAt(right - m);

                s2Count[incoming - 'a']++;
                s2Count[outgoing - 'a']--;

                if (Arrays.equals(s1Count, s2Count)) {
                    return true;
                }
            }

            return false;
        }
    }

### Complexity Analysis

- **Time Complexity:** O(n)
  - Initializing frequency arrays takes O(m).
  - Sliding the window takes O(n - m).
  - Each comparison checks 26 elements, which is constant time.
  - Overall: O(m + 26n) = O(n).
- **Space Complexity:** O(1)
  - Two fixed-size frequency arrays of 26 elements are used.

---

## Comparison

| Approach | Time Complexity | Space Complexity |
|---|---|---|
| Brute Force | O(n × m log m) | O(m) |
| Sliding Window + Frequency Array | O(n) | O(1) |

**Optimal Approach:** Fixed-Size Sliding Window + Frequency Array.

---

## Important Interview Concepts

### 1. How to recognize this pattern?

Look for these clues:

- Check whether a permutation exists inside another string.
- Find an anagram inside a string.
- Find a substring with the same character frequencies.
- Substring length must equal the pattern length.

These clues suggest **Fixed-Size Sliding Window + Frequency Counting**.

### 2. Difference between the two problems

| Problem | Expected Output |
|---|---|
| Find All Anagrams in a String | Return all starting indices |
| Permutation in String | Return true or false |

Both problems use the same underlying technique.

### 3. Important Java expressions

Add incoming character:

    s2Count[s2.charAt(right) - 'a']++;

Remove outgoing character:

    s2Count[s2.charAt(right - m)]--;

Compare frequencies:

    Arrays.equals(s1Count, s2Count)

Note: This implementation assumes both strings contain lowercase English letters (`a` to `z`).
