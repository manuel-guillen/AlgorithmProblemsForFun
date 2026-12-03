# Two Sorted-Array Median

Finding the median of two sorted arrays in logarithmic time.

## Problem
[LeetCode Problem #4](https://leetcode.com/problems/median-of-two-sorted-arrays/description/)

Given two sorted arrays of integers, of size `m` and `n`,  find the median of the collective sample of integers, in logarithmic time, that is, `O(log(m+n))`

## Solution Approach
Use a recursive divide-and-conquer approach that repeatedly discards elements that cannot be the median, working on index ranges of the original arrays rather than copying them.

1. **Empty array:** if either array is empty, return the median of the other one directly.
2. **Compare medians:** find the median of each array's current range, `m_a` and `m_b`.
   - If they are equal, that value is the combined median.
   - If `m_a < m_b`, the combined median lies between them, so drop the same number of elements from the low end
     of `a` and from the high end of `b`. Dropping equally from both sides keeps the combined median unchanged.
     (Symmetrically for `m_a > m_b`.)
   - The number dropped is `(min(m, n) - 1) / 2`, about half of the smaller range, so the smaller range halves
     on each step.
3. **Base cases:** once either range has only 1 or 2 elements left, the median is computed directly by finding where
   those 1 or 2 values fall around the middle of the other range.

The recursion is tail-recursive (`@tailrec`), so it runs in `O(log(min(m, n)))` time, within the required
`O(log(m+n))`, and uses `O(1)` extra space.

## Programming Language
**Scala**. The solution is `Main.findMedianSortedArrays` in `src/Main.scala`.
