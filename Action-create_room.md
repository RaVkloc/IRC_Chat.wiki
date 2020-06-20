## Client

Client send request as following:

> `**ConLen**:18\0**Action**:3\0**Token**:8f9826ff-c2ff-4d4a-849b-e1461eb48f29\0\0**RoomName**:new room\0`

Requirements: Valid token.

## Server
Success response:
> `ConLen:10\0Action:3\0\0Status:OK\0`

Error response:
> `ConLen:21\0Action:3\0\0Status:Invalid token\0`

> `ConLen:51\0ConLen:51\0Action:3\0\0Status:Given name is too long. Maximal length = 64\0`

> `ConLen:67\0ConLen:67\0Action:3\0\0Status:A room with the same name already exists. Try another name.\0`