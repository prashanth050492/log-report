Parse the Apache-style access log located at `/app/access.log` and generate a JSON summary report at `/app/report.json`.



Your solution must satisfy the following criteria:

1\. Count the total number of log requests in the file.

2\. Determine the total number of unique client IP addresses.

3\. Identify the most requested URL path (the top path).

4\. Save the results as a single JSON object in `/app/report.json` with the exact keys: `total\_requests`, `unique\_ips`, and `top\_path`.

