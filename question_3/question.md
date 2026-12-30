# Linux OPPE Question - Question 3

## Problem Statement

Given multiple integers, determine whether each number is a **Special Number**.

A number is called a Special Number if the sum of the factorials of its digits is equal to the number itself.

For example:

- `145` is a Special Number because `1! + 4! + 5! = 1 + 24 + 120 = 145`.
- `123` is not a Special Number because `1! + 2! + 3! = 1 + 2 + 6 = 9`.

Write a Bash script to check each input number.

If the input is `0`, print `0 is an Invalid Number`.

## Instructions

- Write your solution in a file named `script.sh`.
- The solution should be a Bash script.
- Read multiple numbers from standard input, one per line, until EOF.
- Print the result for each number on a separate line.

## Sample Input

```text
1
2
145
40585
123
10
100
0
999999
```

## Sample Output

```text
1 is a Special Number
2 is a Special Number
145 is a Special Number
40585 is a Special Number
123 is not a Special Number
10 is not a Special Number
100 is not a Special Number
0 is an Invalid Number
999999 is not a Special Number
```

## Constraints

- Each input will be a non-negative integer.
- Each input will contain at most 6 digits.
- The input will not contain leading zeros.
