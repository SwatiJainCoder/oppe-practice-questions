# Question 8: Filter and Reformat Web Server Logs

**Difficulty:** Medium

You are given a web server access log. Each line contains an IP address, a timestamp, an HTTP method, a request path, and a status code.

Write a `sed` script named `script.sed` to perform the following operations:

1. Keep only `GET` and `POST` requests whose status codes belong to the 4xx or 5xx range.
2. Remove the IP address and timestamp from each selected record.
3. Convert the HTTP method to lowercase.
4. Print each record in the following format:

   `method request_path status_code`

5. Preserve the original order of the records.

### Input

The input is provided through `input.txt`.

### Output

Print the filtered and reformatted records, one per line.

### Execution

```bash
sed -E -f script.sed input.txt
```
