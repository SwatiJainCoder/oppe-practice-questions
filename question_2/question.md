# Linux OPPE Question - Question 2

## Problem Statement

Given pairs of positive integers, generate a new number by interleaving their digits from left to right.

If one number has fewer digits than the other, append the remaining digits of the longer number at the end.

For example:

- First number: `1234`
- Second number: `567`
- Interleaved number: `1526374`

Another example:

- First number: `246`
- Second number: `13579`
- Interleaved number: `21435679`

Your script must process multiple pairs of numbers until the end of input (EOF).

## Instructions

- Write your script in `script.sh`.
- The script should be executable by your user.
- Read the two positive integers for each test case from standard input, one per line.
- Each pair of consecutive lines represents one test case.
- Print one interleaved number per test case.

## Sample Input

```text
1234
567
246
13579
1
9
123456789
987654321
100
200
7
123456789
123456789
5
```

## Sample Output

```text
1526374
21435679
19
192837465
120000
7123456789
1523456789
```

## Constraints

- Both inputs will be positive integers.
- The numbers will not contain leading zeros.
- Each number will contain at most 9 digits.
- The input will contain an even number of lines.
