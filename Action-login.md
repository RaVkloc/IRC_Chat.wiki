## Client

Client send request as following:

**ConLen**:36\0**Action**:1\0\0**Login**:testtest\0**Password**:testtest\0

Requirements:
Login and password for existing user.

## Server
Success response:
`ConLen:53\0Action:1\0\0Token:8f9826ff-c2ff-4d4a-849b-e1461eb48f29\0Status:OK\0`

Error response:
`ConLen:36\0Action:1\0\0Status:Invalid username or password\0`


