# DPRegexMatch

Solving a RegEx Matching problem using dynamic programming.

## Problem
[LeetCode Problem #10](https://leetcode.com/problems/regular-expression-matching/description/)

Given an input string `s` and a pattern `p`, implement regular expression matching with support for '.' and '*' where:

    '.' Matches any single character.​​​​
    '*' Matches zero or more of the preceding element.

The matching should cover the entire input string (not partial).

## Solution Approach
Use a bottom-up dynamic programming approach (build table up from base case to final solution) after figuring out
recursive relationship between problem and neighboring subproblems.

1. **Tokenize the pattern** into tokens, where each token is a single character (or `.`) optionally marked
   as quantified by a following `*`.
2. **Define the table** `isMatch[i, j]` := the first `i` characters of the string match the first `j` tokens
   of the pattern.
3. **Base case:** `isMatch[0, 0]` is `true` (an empty string matches an empty pattern).
4. **Recurrence:** thinking of the pattern as an automaton, `isMatch[i, j]` is true if any of these holds:
   - `isMatch[i-1, j-1]` and the `i`-th character matches the `j`-th token (consume a character and a token)
   - `isMatch[i-1, j]` and the `j`-th token is quantified and matches the `i`-th character (consume a
     character, stay on the quantified token)
   - `isMatch[i, j-1]` and the `j`-th token is quantified (skip the token, matching it zero times)
5. **Answer:** `isMatch[m, n]`, for a string of length `m` and a pattern of `n` tokens.

This runs in `O(m·n)` time and space.

## Programming Language
**C#** (.NET 8), with unit tests written using xUnit and FluentAssertions.

- `BottomUpSolution/src`: the solution (`Program.IsMatch`)
- `BottomUpSolution/tests`: the unit tests (run with `dotnet test` from the `DPRegexMatch` folder)

