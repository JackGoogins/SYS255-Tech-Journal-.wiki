### Successful Log

| Field Value | Field Name |
| ----------- | ---------- | 
| 10.0.5.50   | Client’s IP Address|
| -           |  Hyphen, indicates the requested information is not available (will not show unless identity request is on) |
| [25/Oct/2021 : 12:27:02 -0400] |The time that the request was received. The format is: [day/month/year:hour:minute:second zone] |
| “GET /HTTP/1.1 | Actual request 
| 200 | Response code or  status code, reveals whether the request resulted in a successful response (codes beginning in 2)
| 110 | indicates the size of the object (in bytes)
| http://10.0.5.4/ (or “-”) | URL of the referer
| Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/95.0.4638.54 Safari/537.36 | Detailed information about the browser of the user that made the request.

### Unsuccessful Log

| Field Value | Field Name |
| ----------- | ---------- | 
| 10.0.5.50   | Client’s IP Address|
| -           |  Hyphen, indicates the requested information is not available (will not show unless identity request is on) |
| [25/Oct/2021 : 12:27:02 -0400] |The time that the request was received. The format is: [day/month/year:hour:minute:second zone] |
| GET /doesnotexist.html /HTTP/1.1 | Actual request |
| 400 | Response code or  status code which indicates that there is an error caused by the client. |
| 209|  indicates the size of the object (in bytes)
| http://web01.john.local/doesnotexist.html (or “-”)| URL of the referer
| Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/95.0.4638.54 Safari/537.36 | Detailed information about the browser of the user that made the request.







 