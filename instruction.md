There is an Apache-style access log at `/app/access.log`. Parse it and write a summary
report as a JSON object to `/app/report.json`.

The task is complete when all of the following are true:

1. `/app/report.json` exists and contains valid JSON.
2. The JSON is an object whose keys are exactly `total_requests`, `unique_ips`, and
   `top_path` — no more, no fewer.
3. `total_requests` is an integer equal to the number of request lines in
   `/app/access.log`.
4. `unique_ips` is an integer equal to the number of distinct client IP addresses,
   where the client IP is the first whitespace-separated field on each line.
5. `top_path` is a string equal to the request path that appears most often. The method
   and path are inside the quoted request field, e.g. for `"GET /index.html HTTP/1.1"`
   the path is `/index.html`.
6. `/app/access.log` is left unmodified.

You have 120 seconds to complete this task. Do not fetch task-specific answers or hints from the internet.
