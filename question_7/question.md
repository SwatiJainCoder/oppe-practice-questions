# Question 7: Clean and Normalize a Configuration File

**Difficulty:** Medium

You are given a configuration file containing comments, blank lines, and settings with inconsistent spacing.

Write a `sed` script named `script.sed` to perform the following operations:

1. Remove all blank lines.
2. Remove comment lines (lines where the first non-space character is `#`).
3. Remove leading and trailing spaces or tabs from the remaining lines.
4. Remove spaces around the `=` sign.
5. Preserve the original order of the settings.

### Input

The input is provided through `input.txt`.

### Output

Print the cleaned configuration settings, one per line.

### Execution

```bash
sed -E -f script.sed input.txt
```
```

