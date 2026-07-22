# Longest Valid Parentheses

## Problem
Given a string containing only '(' and ')', return the length of the longest valid (well-formed) parentheses substring.

## Approach
- Use a stack to store indices.
- Initialize the stack with `-1` as the base index.
- For each character:
  - If `'('`, push its index.
  - If `')'`, pop the stack.
    - If the stack becomes empty, push the current index.
    - Otherwise, update the maximum length using the current index and the top of the stack.

## Complexity
- Time: O(n)
- Space: O(n)
