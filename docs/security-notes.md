# API access

Authentication checks identity. Authorization checks permissions.
Spring uses the first matching rule. The admin rule comes before /api/** so a student cannot read the report.

| GET | Anonymous | USER | ADMIN |
| --- | --- | --- | --- |
| /api/public/ping | 200 | 200 | 200 |
| /api/hello | 401 | 200 | 200 |
| /api/admin/report | 401 | 403 | 200 |

401 means credentials are missing or invalid. 403 means the signed-in user lacks permission.
BCrypt uses a salt and a slow hash to make password guessing harder.
The two lab accounts are recreated at startup. For MySQL, store usernames, hashes and roles in tables and load them through a repository and UserDetailsService.
