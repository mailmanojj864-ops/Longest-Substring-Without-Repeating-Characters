# Longest-Substring-Without-Repeating-Characters
C implementation of Longest Substring Without Repeating Characters (LeetCode #3).
# Longest Substring Without Repeating Characters (C)

This repository contains an efficient and clean **C implementation** of **LeetCode Problem 3: Longest Substring Without Repeating Characters**.

The solution uses the **Sliding Window** technique to achieve optimal performance and is fully accepted on LeetCode.

---

## 🔍 Problem Statement

Given a string `s`, find the length of the **longest substring** without repeating characters.

### Examples

| Input        | Output |
|-------------|--------|
| `"abcabcbb"` | `3` |
| `"bbbbb"`    | `1` |
| `"pwwkew"`   | `3` |

> Note: The answer must be a **substring**, not a subsequence.

---

## 💡 Approach

- Use two pointers (`left` and `right`) to maintain a sliding window.
- Track the **last seen index** of each character using an array.
- If a duplicate character appears within the window, move the `left` pointer forward.
- Update the maximum substring length dynamically.

This approach avoids unnecessary recomputation and ensures linear time complexity.

---

## ⚙️ Complexity Analysis

- **Time Complexity:** `O(n)`
- **Space Complexity:** `O(1)` (constant space for ASCII characters)


