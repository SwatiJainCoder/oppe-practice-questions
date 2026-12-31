# Question 9: Extract and Reformat Employee Email Addresses

**Difficulty:** Medium

You are given a file containing employee details. Some records contain an email address, while others do not.

Write a `sed` script named `script.sed` to perform the following operations:

1. Ignore records that do not contain an `Email:` field.
2. Extract only the email address from the records containing it.
3. Convert all extracted email addresses to lowercase.
4. Print one email address per line.

Assume that email addresses contain no whitespace and are followed by whitespace or the end of the line.

### Input

The input is provided through `input.txt`.

### Output

Print the extracted email addresses in lowercase, one per line.

### Execution

```bash
sed -E -n -f script.sed input.txt
```
