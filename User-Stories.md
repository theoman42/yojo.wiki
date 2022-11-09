## 1. Home/Servers
### CREATE
- A logged in user should be able to create and name a home (and eventually establish whether it is a public or private room w key)

#### Acceptance Criteria: I should be able to...
- In the navbar, click the + symbol to create a home
- The create home modal will appear and the user will have the ability to name a room.
- Once submitted, the user's room will appear in the left hand navbar 

### READ
- As a logged in user, I want to see all public homes

#### Acceptance Criteria: I should be able to...
- Click the explore button on the navbar
- Once clicked, an explore page with all public homes will appear.
- Clicking on any home icon will prompt a modal asking whether you want to join the home.
- On click, you will be able to join a room, and the home icon will appear in your navbar.

### UPDATE
- As a logged in user, I want to update the name of my home. (Additional setting options may exist, still in development)

#### Acceptance Criteria: I should be able to...
- Enter into the respective home.
- Select the gear icon on the top left next to the home's name for the setting's modal to prompt.
- Input the new name and hit enter.
- Top left name should now be updated.

### DELETE
- As a logged in user, I want to be able to delete a post of mine.

#### Acceptance Criteria: I should be able to...
- Select the same gear icon on the top left next to the home's name when in home.
- Select delete when settings modal displays.
- Home should disappear forever.

## 2. Rooms/Channels

### Create
- Owner's of home's may create rooms/channels within their home

#### Acceptance Criteria: I should be able to...
- Enter into a home.
- Within the home specific navbar, select the plus button
- Enter in the name of the room to signify it's purpose.
- On submission, the room should appear in the home specific navbar.

### READ
- Within each home, all associated rooms should appear in the home specific navbar.

#### Acceptance Criteria: I should be able to...
- Select a home on the main navbar
- See all available rooms within respective home

### UPDATE
- As the home owner, I want to update the room settings

#### Acceptance Criteria: I should be able to...
- The home owner should see a gears icon next to the room name on the home navbar menu
- Select the gear icon to prompt the settings modal
- Enter a new name for the room and submit
- The new name should render after submission in the home navbar menu

### DELETE
- As a logged in user, I want to be able to delete a post of mine.
- As well the owner of the post can delete any comment on their post

#### Acceptance Criteria: I should be able to...
- Click a button on the post associated to the comment to delete the comment 
- Will only render a delete button if you are the owner of the comment or post

## 3. Likes
### Create
- As the user when scrolling through the feed you will be able to click a like button to like a post.
- Heart icon fills with color  

### Read
- The user will click a number next to the like button to see every other user who liked the post.
- A post will display the number of likes it has received underneath the image.

### Delete
- The user can click the like button again to dislike the post.
- Heart removes fill on heart icon

## 4. Followers

### Create
- Through the explore page, comments, or likes on other's posts, visit a new user's profile and click the follow button.
- After hitting follow button, button transforms into following icon.

### Read
- On any profile, click on the followers or following to display all associated users.

### Delete
- The user can click the following button.
- Clicking the button will render a modal to confirm your decision (unfollow, cancel).
- Selecting unfollow will revert the original following button back to the unfollow state.
- Cancel will close the modal

