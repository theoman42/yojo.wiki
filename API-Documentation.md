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


## User Endpoints

### /users
- Get: Get all users

### /users/:userId
- Get: Get user


## Direct Messaging

### /me/dm
- Get: Get all active direct messaging channels
- Post: Create new direct messaging channel

### /me/dm/:dmId
- Get: Get all messages corresponding to dmId
- Post: Send a message
- Delete: Delete direct messaging Channel

## Home Endpoints

### /homes
- Get: Get all Homes (for explore page)
- Post: Create new room

### /homes/:homeId
- Put: Update new room
- Delete: Delete existing room

### /homes/:homeId/rooms/
- Get: Get all rooms associated with room
- Post: Create new room

### /homes/:homeId/rooms/:roomId
- Put: Update new room
- Delete: Delete existing room

### /homes/:homeId/rooms/:roomId/users
- Get: Get all messages associated with room
- Post: Send a new message

### /homes/:homeId/rooms/:roomId/messages
- Get: Get all messages associated with room
- Post: Send a new message

### /homes/:homeId/rooms/:roomId/gameState
- Get: Get Current State of Game
- Post: Create new game
- Put: Update the state of Game








