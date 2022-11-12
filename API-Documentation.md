Welcome to the Instagram-Group-Project wiki!


## API Documentation


## Session Endpoints

### /me
- GET: Returns current user's information
- PUT: Updates a user's information
- DELETE: Deletes current user

### /login
- POST: Logins in user and returns current user's information

### /signup
- POST: Creates a new user, logins in user, and returns current user's information

## Direct Messaging

### /me/dm
- Get: Get all active direct messaging channels
- Post: Create new direct messaging channel

### /me/dm/:dmId
- Get: Get all messages corresponding to dmId
- Post: Send a message
- Delete: Delete direct messaging Channel

## Home Endpoints

### /home
- Get: Get all Homes (for explore page)
- Post: Create new room

### /home/:homeId
- Put: Update new room
- Delete: Delete existing room

### /home/:homeId/room/
- Get: Get all rooms associated with room
- Post: Create new room

### /home/:homeId/room/:roomId
- Put: Update new room
- Delete: Delete existing room

### /home/:homeId/room/:roomId/messages
- Get: Get all messages associated with room
- Post: Send a new message

### /home/:homeId/room/:roomId/gameState
- Get: Get Current State of Game
- Post: Create new game
- Put: Update the state of Game








