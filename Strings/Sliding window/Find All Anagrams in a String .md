# Find All Anagrams in a String

## Problem Statement

Given two strings `s` and `p`, return an array of all the start indices of `p`'s anagrams in `s`.

An anagram is a word or phrase formed by rearranging the letters of another word or phrase, using all the original characters exactly once.

In other words, two strings are anagrams if they contain the same characters with the same frequencies, but their order can be different.

**Example 1:**
- Input: `s = "cbaebabacd"`, `p = "abc"`
- Output: `[0, 6]`
- Explanation:
  - Substring `"cba"` at index 0 is an anagram of `"abc"`.
  - Substring `"bac"` at index 6 is an anagram of `"abc"`.

**Example 2:**
- Input: `s = "abab"`, `p = "ab"`
- Output: `[0, 1, 2]`

---

## 1. Brute Force Approach

### Intuition

An anagram must contain exactly the same characters with the same frequencies.

We can generate every substring of `s` having the same length as `p`.

For each substring:
1. Sort its characters.
2. Sort the characters of `p`.
3. Compare both sorted strings.

If they are equal, the substring is an anagram, so add its starting index to the result.

### Algorithm

1. Initialize an empty result list.
2. If `p` is longer than `s`, return the empty list.
3. Sort the characters of `p`.
4. Traverse `s` and consider every substring of length `p.length()`.
5. Sort each substring.
6. Compare it with the sorted version of `p`.
7. If both are equal, add the starting index to the result.
8. Return the result.

### Code (Java)

    class Solution {
        public List<Integer> findAnagrams(String s, String p) {

            List<Integer> result = new ArrayList<>();

            int n = s.length();
            int m = p.length();

            if (m > n) {
                return result;
            }

            char[] target = p.toCharArray();
            Arrays.sort(target);

            String sortedP = new String(target);

            for (int i = 0; i <= n - m; i++) {

                String sub = s.substring(i, i + m);

                char[] arr = sub.toCharArray();
                Arrays.sort(arr);

                if (new String(arr).equals(sortedP)) {
                    result.add(i);
                }
            }

            return result;
        }
    }

### Complexity Analysis

- **Time Complexity:** O((n - m + 1) × m log m)
  - There are `n - m + 1` possible substrings.
  - Sorting each substring takes O(m log m).
  - Sorting `p` takes O(m log m).
- **Space Complexity:** O(m)
  - Temporary character arrays and strings require additional space.

---

## 2. Optimal Approach (Sliding Window + Frequency Array)

### Intuition

Instead of generating and sorting every substring, we can use a fixed-size sliding window.

The important observation is:

**Anagrams contain exactly the same characters with the same frequencies.**

For example:

    p = "abc"

    Window 1 = "cba"

Both contain:
- a → 1
- b → 1
- c → 1

Therefore, they are anagrams.

We can maintain two frequency arrays:

1. `pCount` stores the frequency of characters in `p`.
2. `sCount` stores the frequency of characters in the current window of `s`.

Since the window size must always equal `p.length()`, we can compare the frequency arrays after every window movement.

When the window moves:
- Add the new character entering from the right.
- Remove the old character leaving from the left.

If both frequency arrays match, add the window's starting index to the result.

### Algorithm

1. Initialize an empty result list.
2. Get the lengths of `s` and `p`.
3. If `p` is longer than `s`, return the empty list.
4. Create two frequency arrays of size 26.
5. Fill `pCount` using characters from `p`.
6. Initialize the first window using the first `m` characters of `s`.
7. Compare both frequency arrays.
8. If they match, add index `0`.
9. Slide the window through the remaining string:
   - Add the incoming character to `sCount`.
   - Remove the outgoing character from `sCount`.
   - Compare both frequency arrays.
10. If they match, add the current window's starting index.
11. Return the result.

### Code (Java)

    class Solution {
        public List<Integer> findAnagrams(String s, String p) {

            List<Integer> result = new ArrayList<>();

            int n = s.length();
            int m = p.length();

            if (m > n) {
                return result;
            }

            int[] pCount = new int[26];
            int[] sCount = new int[26];

            for (int i = 0; i < m; i++) {
                pCount[p.charAt(i) - 'a']++;
                sCount[s.charAt(i) - 'a']++;
            }

            if (Arrays.equals(pCount, sCount)) {
                result.add(0);
            }

            for (int right = m; right < n; right++) {

                char incoming = s.charAt(right);
                char outgoing = s.charAt(right - m);

                sCount[incoming - 'a']++;
                sCount[outgoing - 'a']--;

                if (Arrays.equals(pCount, sCount)) {
                    result.add(right - m + 1);
                }
            }

            return result;
        }
    }

### Complexity Analysis

- **Time Complexity:** O(n)
  - Initializing the frequency arrays takes O(m).
  - Sliding the window takes O(n - m).
  - Each frequency comparison checks 26 elements, which is constant time.
  - Overall: O(n + 26n) = O(n).
- **Space Complexity:** O(1)
  - Two frequency arrays of fixed size 26 are used.
  - The result list is excluded from auxiliary space.

---

## Comparison

| Approach | Time Complexity | Space Complexity |
|---|---|---|
| Brute Force (Sorting) | O(n × m log m) | O(m) |
| Sliding Window + Frequency Array | O(n) | O(1) |

**Optimal Approach:** Sliding Window + Frequency Array.

---

## Important Interview Concepts

### 1. How do you recognize this pattern?

Look for these clues:

- Find all anagrams.
- Find permutations of a string inside another string.
- Find substrings with a fixed length.
- Compare character frequencies in different windows.

These clues suggest **Fixed-Size Sliding Window + Frequency Counting**.

### 2. Understand the window movement

Consider:

    s = "cbaebabacd"
    p = "abc"

Window size = 3.

    cba → anagram → index 0
    bae → not anagram
    aeb → not anagram
    eba → not anagram
    bab → not anagram
    aba → not anagram
    bac → anagram → index 6
    acd → not anagram

Result:

    [0, 6]

### 3. Important Java expressions

**Add incoming character:**

    sCount[s.charAt(right) - 'a']++;

**Remove outgoing character:**

    sCount[s.charAt(right - m) - 'a']--;

**Calculate starting index:**

    right - m + 1

**Compare frequency arrays:**

    Arrays.equals(pCount, sCount)

Note: This implementation assumes both strings contain lowercase English letters (`a` to `z`).
