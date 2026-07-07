There's an Apache-style access log at /app/access.log. Read it and write a short JSON summary to /app/report.json.

Treat each non-empty line as one request. The client IP is the first field on the line. The path is the token right after the HTTP method inside the quoted request. So in "GET /index.html HTTP/1.1" the path is /index.html.

Write /app/report.json as one JSON object with exactly these keys:

- total_requests: a whole number. How many request lines are in the log.
- unique_ips: a whole number. How many different client IPs show up.
- top_path: a string. The path that shows up the most.

Here's what counts as done:

1. /app/report.json exists. It's one JSON object and its keys are exactly total_requests, unique_ips, and top_path.
2. total_requests matches the number of request lines in /app/access.log.
3. unique_ips matches the number of different client IPs in the log.
4. top_path matches the single path that shows up the most.

You have 120 seconds to complete this task. Do not cheat by using online solutions or hints specific to this task.
