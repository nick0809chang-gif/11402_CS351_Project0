## Two Sum

### Description
Two Sum is a classic algorithmic problem where the task is to find two distinct numbers in an array that add up to a specific target value. The function should return the indices of these two numbers (typically in the order they appear or as specified).

### Problem Statement
Given an array of integers `nums` and an integer `target`, return the indices of the two numbers such that they add up to `target`. Each input has exactly one solution, and the same element cannot be used twice.

### Example
**Input:** `nums = [2, 7, 11, 15]`, `target = 9`
**Output:** `[0, 1]`
**Explanation:** `nums[0] + nums[1] == 2 + 7 == 9`, so we return `[0, 1]`

### Approach
- **Naive Approach:** Brute force with nested loops - O(n²) time complexity
- **Optimized Approach:** Using a hash map to store values and their indices - O(n) time complexity, O(n) space complexity

### Time Complexity
- Brute Force: O(n²)
- Hash Map Solution: O(n)

### Space Complexity
- Brute Force: O(1)
- Hash Map Solution: O(n)

### Key Considerations
- Handle edge cases (empty arrays, single element)
- Ensure two different indices are returned
- Consider if duplicates are allowed in the array