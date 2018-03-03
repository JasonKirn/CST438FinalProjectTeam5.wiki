### 1. As a user, I should be able to login to my personal account, so that I can post information about my interests and find other accounts with similar interests
* When I click login, I should go to a login page
* Once logged in, it should show I’m logged in
* User log in is logged/time stamped for admin logs 
* Login is encrypted to keep privacy
* Logout button will be placed at upper right corner to log out

### 2. As a user, I should be to use the direct message page to message other user accounts, this allows me to communicate with other users
* Click button on another user’s profile that brings up separate page that acts as a chat box
* Users should not be able to message themselves
* When I click the send button, input area is cleared and message is sent          to other user.
* When I press enter, input area is cleared and message is sent to other user
* Message history is logged and saved to database for user to see when they come back to direct messages
* These updates for the chat log will happen in real time

### 3. As a user, I should be able to add other users as friends, this will allow me to show interest in certain other users
* There should be a friend button on user profiles
* Once the button is pressed, it should send a friend request to the user
* Once the receiving user accepts the request, it should notify the sender
* A completed friend request will be logged in the database and saved for each user
* Add functionality so that you can’t friend yourself
* Add functionality that doesn’t allow you to send multiple friend requests to one user when a request is pending
* Add functionality that allows a user to remove a friend

### 4. As a user, I should be able to upload my own profile picture and edit my profile, this will allow me to have a picture/text that represents me as a user
* Optional for users
* Can do this by pressing edit profile button
* Text box should appear for writing summary of user after pressing edit button
* Add profile picture button should appear once edit profile button is pressed
* Add profile picture button will allow user to upload a picture from their local machine to use as a profile picture
* Profile picture will be saved onto database

### 5. As a user, I should be able to link up my Twitter account to my user account, this will allow for my Twitter posts to show up on my user page
* Optional for users
* Option for this can be seen on your profile setup
* User should press button and then site uses api call to Twitter to show user Twitter posts on their page
* Api will be called in the background of user login to not hinder user experience
* The result of Twitter posts by said user will then be displayed on their user page when they or other users visit it

### 6. As a user, I should be able to check out a catalog of interests and set my interests, this allows me to show other users what my interests are
* Shown as a tab on user profiles
* Should be able to change at any time
* Press a button to then set interests via radio buttons
* Custom interests may be added

### 7. As a user, I should be able to press a button to find users with similar interests, this allows me to find other users with similar interests
* Have button on main website page
* Should only search for similar users when pressed using an algorithm
* Results may be paginated to improve user experience

### 8. As a user, I should be able to update my own personal status message, friends will be notified when it is changed
* Have a button on profile page to update status
* After entering new status, hit confirm status update to update status
* Friend users should be notified of status update

### 9. As a user, I should be able to add my location to my profile, other users can see this but it will be turned off by default
* Default will have it off
* Can press button on user page to set location
* Uses google maps to get location and set location
* Can view other user’s locations if other users allow it

### 10. As a user, I should be able to see user's friends on their profile, this will allow me to see who is friends with who on user pages
* Friends will be displayed based on accepted friend requests
* Shown on all user pages