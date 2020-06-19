## Client

Client send request as following:

> **ConLen**:0\0**Action**:7\0**Token**:8f9826ff-c2ff-4d4a-849b-e1461eb48f29\0\0

Requirements:
User must be logged in and be in any room.

## Server
Success response:
> `ConLen:25\0Action:7\0\0UsersList:test\0Status:OK\0`

Error responses:

> `ConLen:26\0Action:7\0\0Status:No room is active.\0`

> `ConLen:21\0Action:7\0\0Status:Invalid token\0`

