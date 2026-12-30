# Linux OPPE Question - Question 6

## Problem Statement

You are given two files containing a list of student names, one name per line.

Write an AWK script to print the names that appear in both files.

The comparison should be case-sensitive.

## Instructions

- Write your solution in a file named `script.awk`.
- The solution should be an AWK script, not a shell script.
- The script will be executed as follows:

```bash
gawk -f script.awk students1.txt students2.txt
```

## Sample Input

**students1.txt**

```text
Alice
Bob
Charlie
David
Eve
```

**students2.txt**

```text
Bob
Eve
Frank
Alice
Grace
```

## Sample Output

```text
Bob
Eve
Alice
```

## Constraints

- Each file contains one student name per line.
- Names contain no spaces.
- The comparison is case-sensitive.
- A name should be printed only once.
- The files may contain different numbers of lines.
