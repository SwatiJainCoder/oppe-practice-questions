# Linux OPPE Question - Question 4

## Problem Statement

You are given the access log of a web server. Each line contains a single request served by the server in the following format:

```text
YYYY-MM-DD HH:MM:SS IP METHOD PATH STATUS
```

Where:

- `YYYY-MM-DD` is the date of the request.
- `HH:MM:SS` is the time of the request.
- `IP` is the IPv4 address of the client.
- `METHOD` is the HTTP method (e.g., GET, POST, PUT, DELETE).
- `PATH` is the requested path; it does not contain any spaces.
- `STATUS` is the three-digit HTTP status code of the response.

Write a sed script to print only the failed GET and POST requests. A request is considered failed if its status code belongs to either the `4xx` range (400–499) or the `5xx` range (500–599).

For each matching request:

- Remove the IP address from the output.
- Convert the HTTP method to lowercase.

## Instructions

- Write your script in `script.sed` file.
- It should be a sed script, not a Bash script.
- The script will be executed as follows:

```bash
sed -Ef script.sed < access.log
```

## Sample Input

```log
2026-09-14 09:00:03 192.168.1.10 GET /index.html 200
2026-09-14 09:00:07 10.0.0.5 POST /login 401
2026-09-14 09:00:12 10.0.0.5 POST /login 200
2026-09-14 09:00:15 172.16.0.2 GET /api/orders 500
2026-09-14 09:00:21 192.168.1.11 GET /errors/500.html 200
2026-09-14 09:00:26 10.0.0.6 PUT /api/cart 503
2026-09-14 09:00:30 172.16.0.3 GET /static/app.js 304
2026-09-14 09:00:34 192.168.1.10 DELETE /api/users 403
2026-09-14 09:00:39 10.0.0.6 GET /api/orders/502 404
2026-09-14 09:00:45 192.168.1.11 GET /search 502
2026-09-14 09:00:50 10.0.0.7 POST /api/payment 422
2026-09-14 09:00:55 172.16.0.4 GET /dashboard 503
```

## Sample Output

```log
2026-09-14 09:00:07 post /login 401
2026-09-14 09:00:15 get /api/orders 500
2026-09-14 09:00:45 get /search 502
2026-09-14 09:00:50 post /api/payment 422
2026-09-14 09:00:55 get /dashboard 503
```

## Constraints

- The log file can contain any number of lines.
- The status code is always the last field of the line.
- The path may contain digits, including numbers in the `4xx` and `5xx` ranges. Only the status code determines whether a request failed.
- Only GET and POST requests should be considered.
- HTTP methods in the input are always uppercase.
- The output should not contain the IP address.
- The output HTTP method should be in lowercase.
- All fields other than the IP address and HTTP method must remain unchanged.
