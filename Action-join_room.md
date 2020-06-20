## Client

Client send request as following:

> **ConLen**:18\0**Action**:4\0**Token**:8f9826ff-c2ff-4d4a-849b-e1461eb48f29\0\0**RoomName**:new room\0

Requirements: Existing room name and valid token.

## Server
Success response:
> `ConLen:28\0Action:4\0\0RoomName:new room\0Status:OK\0`

Error response:
> `ConLen:21\0Action:4\0\0Status:Invalid token\0`

> `ConLen:49\0ConLen:49\0Action:4\0\0Status:Unable to get room's id. Try again later.\0`
