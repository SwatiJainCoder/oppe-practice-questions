# Question 10: Process a Multi-Line Deployment Report

**Difficulty:** Hard

You are given a deployment report containing multiple service sections. Each section starts with `BEGIN service_name` and ends with `END service_name`.

Write a `sed` script named `script.sed` to perform the following operations:

1. Process only the section belonging to the `payments` service.
2. Exclude the `BEGIN payments` and `END payments` marker lines.
3. Remove blank lines and comment lines (lines where the first non-space character is `#`) from the selected section.
4. Replace every occurrence of `SUCCESS` with `OK`.
5. Replace every occurrence of `FAILED` with `ERROR`.
6. Preserve the original order of the remaining lines.

Assume that the `payments` section appears exactly once and is properly closed.

### Input

The input is provided through `input.txt`.

### Output

Print the processed contents of the `payments` section, one line at a time.

### Execution

```bash
sed -E -n -f script.sed input.txt
```
