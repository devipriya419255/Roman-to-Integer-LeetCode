# 🏛️ LeetCode 13: Roman to Integer (C++)

A robust and efficient C++ implementation to convert Roman numeral strings into their corresponding integer values.

## 📖 Problem Description
Roman numerals are represented by seven symbols: `I`, `V`, `X`, `L`, `C`, `D`, and `M`. Generally, numerals are written from largest to smallest (left to right). However, if a smaller value appears before a larger one, it is subtracted (e.g., `IV` = 4, `IX` = 9).

### Example
- **Input:** `s = "MCMXCIV"`
- **Output:** `1994`
- **Explanation:** M = 1000, CM = 900, XC = 90, and IV = 4.

## 🛠️ Technical Approach
This solution uses a **Hash Map and Comparison** strategy:
1. **Mapping:** An `std::unordered_map<char, int>` stores the seven standard Roman symbols and their values.
2. **Subtraction Rule:** While iterating through the string, we compare the current character's value with the value of the next character:
   - If `value[current] < value[next]`, we **subtract** the current value from the total (handles cases like `IV` or `XC`).
   - Otherwise, we **add** the value to the total.
3. **Efficiency:** Using `unordered_map` provides $O(1)$ average time complexity for value lookups.

## 📊 Complexity Analysis
- **Time Complexity:** $O(n)$ — Where $n$ is the length of the string. We perform exactly one pass through the input.
- **Space Complexity:** $O(1)$ — The map size is fixed (only 7 characters), and we use a few integer variables.

## 💡 Key Edge Cases Handled
- **Single Character Strings:** (e.g., `"I"`, `"X"`).
- **Subtractive Combinations:** Correctly identifies and processes all six standard subtraction cases.
- **Maximum Constraints:** Handles valid Roman numerals up to 3999 within 32-bit integer limits.
