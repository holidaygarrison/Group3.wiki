# **Feature 1**: A user should be able to login into their account be to able to connect with their friends and access their timeline.

**Test Case 1**: CreateAccount
* Inputs - Username, Password, First Name, Last Name, Gender, Birthday, Email
* Expected Output - The ID corresponding to the saved information in the database
* Produced Output - The ID corresponding to the saved information in the database

**Test Case 2**: DeleteAccount
* Inputs - Username
* Expected Output - True
* Produced Output - True

**Test Case 3**: CheckPWD
* Inputs - Username, Password
* Expected Output - True
* Produced Output - True

# **Feature 2**: A user should be able to compose, edit, and post status on his/her timeline.

**Test Case 1**: CreatePost
* Inputs - Username, Message, Image
* Expected Output - ID associated with correctly saved post information
* Produced Output - ID associated with correctly saved post information

**Test Case 2**: EditPost
* Inputs - Post ID, New Message, New Image
* Expected Output - True, post information correctly updated in database
* Produced Output - True, post information correctly updated in database

**Test Case 3**: DeletePost
* Inputs - Post ID
* Expected Output - True and information removed from database
* Produced Output - True and information removed from database

# **Feature 3**: A user should be able to send and accept friend requests from others which will allow them to be friends with others and enable them to interact with them.

**Test Case 1**: InitiateRequest
* Inputs - Sender, Receiver
* Expected Output - ID associated with the correctly saved information in the database
* Produced Output - ID associated with the correctly saved information in the database

**Test Case 2**: CheckRequest
* Inputs - Sender, Receiver
* Expected Output - 1 when Sender has sent Receiver a request, 2 when Receiver has sent Sender a request, 0 when no request has been sent between Sender and Receiver
* Produced Output - 1 when Sender has sent Receiver a request, 2 when Receiver has sent Sender a request, 0 when no request has been sent between Sender and Receiver

**Test Case 3**: GetRequestsFor
* Inputs - Receiver
* Expected Output - An array containing the requests sent to receiver
* Produced Output - An array containing the requests sent to receiver

**Test Case 4**: DeleteRequestsFor
* Inputs - User 1, User 2
* Expected Output - True
* Produced Output - True

# **Feature 4**: A user should be able to like, comment, and share the status/timeline post of their friends.

**Test Case 1**: LikePost
* Inputs - Username of Liker, Post ID
* Expected Output - Username added to likes on post
* Produced Output - Username added to likes on post

**Test Case 2**: SharePost
* Inputs - Username of sharer, Post ID, New Message
* Expected Output - New Post ID associated with the correctly saved information of the new post
* Produced Output - New Post ID associated with the correctly saved information of the new post

**Test Case 3**: MakeComment
* Inputs - Username of Commenter, Post ID, Comment
* Expected Output - New Comment ID associated with the correctly saved information of the new comment
* Produced Output - New Comment ID associated with the correctly saved information of the new comment