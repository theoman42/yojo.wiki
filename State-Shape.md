# Project Planning State Shape

# Slices of State

## Home Page, non logged in user
* state: {
>* session: {}
>* currentUserHomes: {}
>* allPublicHomes: {}
>* currentHomeRooms: {}
>* currentRoomMessages: {}
>* dmMessages: {}
>* gameState: {}
* }

## After Logging In
* state: {
>* session: {userId: int, username: string, firstName: string, lastName: string, email: string, profilePicture: string}
>* currentUserHomes: {homeId: {homeId: int, userId: int, imgUrl: string}, homeId: {homeId: int, userId: int, imgUrl: string}}
>* allPublicHomes: {homeId: {homeId: int, userId: int, imgUrl: string}, homeId: {homeId: int, userId: int, imgUrl: string}}
>* currentHomeRooms: {roomId: {roomId: int, homeId: int, imgUrl: string, users:[]}, roomId: {roomId: {roomId: int, homeId: int, imgUrl: string, users:[]}}
>* currentRoomMessages: {}
>* dmMessages: {}
>* gameState: {}
* }

# Clicking on a home in home

* state: {
>* session: {userId: int, username: string, firstName: string, lastName: string, email: string, profilePicture: string}
>* currentUserHomes: {homeId: {homeId: int, userId: int, imgUrl: string}, homeId: {homeId: int, userId: int, imgUrl: string}}
>* allPublicHomes: {}
>* currentHomeRooms: {roomId: {roomId: int, homeId: int, imgUrl: string, users:[]}, roomId: {roomId: {roomId: int, homeId: int, imgUrl: string, users:[]}}
>* currentRoomMessages: {}
>* dmMessages: {}
>* gameState: {}
* }


# Clicking on a room in current home

* state: {
>* session: {id: int, username: string, firstName: string, lastName: string, email: string, profilePicture: string}
>* currentUserHomes: {homeId: {homeId: int, userId: int, imgUrl: string}, homeId: {homeId: int, userId: int, imgUrl: string}}
>* allPublicHomes: {homeId: {homeId: int, userId: int, imgUrl: string}, homeId: {homeId: int, userId: int, imgUrl: string}}
>* currentHomeRooms: {roomId: {roomId: int, homeId: int, imgUrl: string, users:[]}, roomId: {roomId: {roomId: int, homeId: int, imgUrl: string, users:[]}}
>* currentRoomMessages: {messageId: {user: [], roomId: int, messageBody: string}, messageId: {user: [], roomId: int, messageBody: string}}
>* dmMessages: {}
>* gameState: {gameId: int, roomId: int, userId: int, score int, letter1: string, letter2: string, letter3: string, letter4: string, letter5: string, letter6: string}
* }

# Clicking on a dm chat

* state: {
>* session: {userId: int, username: string, firstName: string, lastName: string, email: string, profilePicture: string}
>* currentUserHomes: {homeId: {homeId: int, userId: int, imgUrl: string}, homeId: {homeId: int, userId: int, imgUrl: string}}
>* allPublicHomes: {}
>* currentHomeRooms: {}
>* currentRoomMessages: {messageId: {user: [], roomId: int, messageBody: string}, messageId: {user: [], roomId: int, messageBody: string}}
>* dmMessages: {messageId: {user: [], dmId: int, messageBody: string}, messageId: {user: [], dmId: int, messageBody: string}}
>* gameState: {}
* }

# Clicking on likes for post to view all likes

* state: {
>* session: { user: {userId: int, username: string, profilePicture: string}}
>* posts: { postId: { image: url, caption: string, likes: int }}
>* users: {userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}}
>* comments: {}
* }

# Clicking on a comments for post

* state: {
>* session: { user: {userId: int, username: string, profilePicture: string}}
>* posts: { postId: { image: url, caption: string, likes: int }}
>* users: {userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}}
>* comments: { commentId: { userId: int , username: string, body: string }, commentId: { userId: int,  username: string, body : string }, commentId: { userId: int, username: string, body: string } }
* }

# Clicking to view all users followers/following

* state: {
>* session: { user: {userId: int, username: string, profilePicture: string}}
>* posts: {}
>* users: {userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}}
>* comments: {}
* }
