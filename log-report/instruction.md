A web-server access log in the standard Apache/NCSA "common log" format is waiting at /app/access.log. Read it, summarize the traffic, and save the summary as JSON to /app/report.json.

Write a single JSON object to /app/report.json with exactly these three keys:

- total_requests (integer): the number of request lines in the log.
- unique_ips (integer): the number of distinct client IP addresses. The client IP is the first whitespace-separated field on each line.
- top_path (string): the request path that was requested most often. The path is the path portion of the HTTP request line — for example, from "GET /path HTTP/1.1" the path is /path. If two paths tie for the most requests, report either one.

Ignore blank lines, and write nothing to /app/report.json besides that one JSON object.

Your work is complete when:

1. /app/report.json exists and contains a single valid JSON object.
2. total_requests equals the number of request lines in /app/access.log.
3. unique_ips equals the number of distinct client IP addresses in the log.
4. top_path is the most frequently requested path in the log.
