# Question 5: Filter and Reformat Transaction Records Using Sed Branching

**Difficulty:** Hard

You are given a file containing transaction records in the following format:

`transaction_id|customer_name|amount|status|payment_mode`

Write a `sed` script named `script.sed` using **branching (`b` or `t`)** to perform the following operations:

1. Keep only records whose status is `FAILED` or `PENDING`.
2. Exclude records whose payment mode is `CASH`.
3. Convert the status and payment mode to lowercase.
4. Reformat each remaining record as:

   `customer_name: transaction_id - amount (status, payment_mode)`

5. Preserve the original order of the records.

Assume that fields do not contain the `|` character and amounts contain only digits and an optional decimal point.

### Input

The input is provided through `input.txt`.

### Output

Print the filtered and reformatted transaction records, one per line.

### Execution

```bash
sed -E -n -f script.sed input.txt
```
