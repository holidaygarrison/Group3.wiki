# **User Story 1**: Register User Account
As a user, I want to be able to register an account to log into Memehub.

**Priority**: High

**Risk**: High

**Core Feature**

**Story Points**: 5

**Sub Stories**:
* As a user, I want to provide my first name, last name, gender, date of birth, email, username, and password, so that I can create an account on Memehub.

**Task Breakdown**:
* We must create a database to store users' information.
* We must create a registration page that includes text boxes for username and password.
* Registration page must have a submit button for the user to click, when pressed the information provided will be checked to ensure it meets the requirements.
     * If the information is correct, the user will be brought to Memehub's homepage.
     * If the information is incorrect, the user will be brought back to the registration form and a popup stating an error has occurred.
* When all the registration information is correct, the user's information will be added to the database.
 
**Acceptance Test**:
1. Click on the Create Account button.
2. Fill out all of the required fields.
3. Ensure each field meets its requirement or an error message will be displayed.
4. Once each field's information is correct, click the submit button to be brought to Memehub's homepage.

**Story is finished: steps were executed and no problems were found.**
 
# **User Story 2**: Login/Logout/Edit User Account
As a user, I want to be able to login/logout to Memehub once I have created an account.

**Priority**: High

**Risk**: Medium

**Core Feature**

**Story Points**: 4

**Sub Stories**:
* As a user, I want to provide my username and password, so that I can log in to my Memehub account.
* As a user, I want the option to log out of my account, so that I can keep my account secure.
* As a user, I want the ability to edit my account, so that I can keep my information up to date.

**Task Breakdown**:
* We must create a login page that includes text boxes for the username and password.
     * Login page must have a submit button for the user to click, when pressed the information provided will be checked to ensure the information provided is linked to an existing account.
     * If the username and password combination is correct, the user will be brought to their feed.
     * If the username and password combination is incorrect, the user will be brought back to the login page where an error stating wrong information has been entered.
* We must include a logout button for the user to click that will log out of the user's account on their device.
* We must create a popup that includes text boxes for editing a user's username, password, and email address.
     * Edit popup must have a Save button for the user to click, when pressed the information provided will be checked to ensure that the information provide is valid and will update the information in the database.
 
**Acceptance Test For Login**:
1. Click on the Login to Account button.
2. Fill out the username and password fields.
3. Once a user's correct login information has been entered, click the login button to be brought to the user's feed.

**Acceptance Test For Logout**:
1. Click on the Logout button to be brought to Memehub's login page.

**Acceptance Test For Edit Account**:
1. Click on the Edit Account button.
2. Edit account information to your liking.
3. Once valid information has been entered, click the Save button to be brought to be user's profile.

**Story is finished: steps were executed and no problems were found.**

# **User Story 3**: Send/Accept Friend Request
As a user, I want to be able to send/accept friend requests from other user accounts.

**Priority**: Medium

**Risk**: Medium

**Core Feature**

**Story Points**: 4

**Sub Stories**:
* As a user, I want to send and accept friend requests, so that I can see what my friends post in my feed.

**Task Breakdown**:
* We must create an Add Friend button that is displayed on the user's profile page.
* When the Add Friend button is pressed, a friend request is sent to that user's account to accept or reject.
     * If the friend request is accepted, the users will be able to like, comment, and share the other's posts and the friend will be added to the user's friends list.
     * If the friend request is rejected, the user's post will not show up in their feed and the friend will not be added to the user's friends list.

 
**Acceptance Test**:
1. Click on the Add Friend button on a user's profile.
2. Once the other user has accepted the friend request, they should both be able to see and interact with each other's posts.

**Story is finished: steps were executed and no problems were found.**

# **User Story 4**: Compose/Edit/Post/Delete Status On Timeline
* As a user, I want to be able to compose, edit, and post status to my timeline.

**Priority**: High

**Risk**: Medium

**Core Feature**

**Story Points**: 3

**Sub Stories**:
* As a user, I want to be able to create a post on my timeline, so that I can share posts with my friends.
* As a user, I want to be able to edit previous posts, so that I can change/update the post.
* As a user, I want to be able to delete previous posts, so that I can remove them from my profile.

**Task Breakdown**:
* We must create a database to store post information.
* We must create a Create Post button that is displayed on the user's feed.
* When the Create Post button is pressed, it opens a text box where the user can enter text and attach a file.
     * Once the post is created, the Post button must be pressed which will add it to my feed for friends to see and the database.
* Previous posts must have an Edit button.
* When the Edit button is pressed, it opens a text box where the previous post is shown and allows the user to edit its contents.
     * Once the post is edited, the Post button must be pressed which will add the edit version back to the user's feed.
* Once the post button has been pressed, the post's information will be added to the database.
* Previous posts must have a Delete Post button.
* When the Delete button is pressed, a popup appears and asks the user if they are sure they want to delete the post.
     * If the user presses 'Yes,' the post is removed from the database and the user's profile.
     * If the user presses 'No,' the popup is exited and nothing changes.

**Acceptance Test Composing a Post**:
1. Click on the Create Post button.
2. Fill out the text box with the content to post.
3. Once completed with the post, click on the Post button.
4. After this, the post should be shown on your profile and feed.

**Acceptance Test Editing a Post**:
1. Click on the Edit (3-dot) button on a previous post.
2. Correct the information in the text box.
3. Once edited, click on the Update button.
4. After this, the edited version of the post should be shown on your profile and feed.

**Acceptance Test Deleting a Post**:
1. Click on the Edit (3-dot) button on a previous post.
2. Click the Delete button.
3. Click on the 'Ok' button to remove the post from your profile and feed.
4. After this, the post should not be shown on your profile and feed.

**Story is finished: steps were executed and no problems were found.**

# **User Story 5**: Like/Comment/Share Status Of Friends
As a user, I want to be able to like, comment, and share my friend's posts.

**Priority**: Medium

**Risk**: Medium

**Core Feature**

**Story Points**: 4

**Sub Stories**:
* As a user, I want to be able to like and comment on a friend's post, so that I can interact with them.
* As a user, I want to be able to share a friend's post, so that I can post it to my feed.

**Task Breakdown**:
* Every post must have Like, Dislike, Comment, and Share buttons.
     * When the like button is pressed, it adds to a counter for totaling likes for the post.
     * When the dislike button is pressed, it adds to a counter for totaling dislikes for the post.
     * When the comment button is pressed, a text box will be opened for the user to compose a comment.
          * Once the comment is completed, the Post button must be pressed to add that comment to the post.
     * When the share button is pressed, the post will be added to the user's profile and feed.
 
**Acceptance Test for Like**:
1. Click on the Like button on a post.
2. Once the button is pressed, the total like count for the post should increase by one.

**Acceptance Test for Dislike**:
1. Click on the Dislike button on a post.
2. Once the button is pressed, the total dislike count for the post should increase by one.

**Acceptance Test for Comment**:
1. Click on the comment button on a post.
2. Compose your comment in the text box.
3. Once the comment is completed, press the Post button and the comment will be shown under the post.

**Acceptance Test for Sharing**:
1. Click on the share button on a post.
2. Once the button is pressed, the post will the added to the user's profile and feed.

**Story is finished: steps were executed and no problems were found.**