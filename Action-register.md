## Client

Client sends request as following:

**ConLen**:36\0**Action**:2\0\0**Login**:testtest\0**Password**:testtest\0

Requirements:
* Login and password are not empty.
* Password is at least 6 characters long.
## Server
Success response:

`ConLen:10\0Action:2\0\0Status:OK\0`

Error response:

`ConLen:64\0Action:2\0\0Status:Given username is already taken. Please try another one.\0`

`ConLen:37\0Action:2\0\0Status:To weak password. Minimum length = 6.\0`

`ConLen:52\0Action:2\0\0Status:Given name is too long. Maximal length = 64.\0`

