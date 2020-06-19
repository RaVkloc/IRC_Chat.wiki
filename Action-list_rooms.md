## Client

Client send request as following:

> **ConLen**:0\0**Action**:5\0**Token**:8f9826ff-c2ff-4d4a-849b-e1461eb48f29\0\0

Requirements: User must be logged in

## Server
Success response:
> `ConLen:24\0Action:5\0\0RoomsList:abc\0Status:OK\0`

Error response:
> `ConLen:21\0Action:5\0\0Status:Invalid token\0`