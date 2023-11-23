# As a user, I should be able to create an account

**Details:**
The user should be able to click the register button and fill in the credentials.

**Acceptance Criteria:**

1. **Registration Form:**
   - Given that I am on the registration page,
   - When I provide valid information in all required fields (such as username, email, first name, last name, and password),
   - Then I should be able to submit the registration form successfully,
   - And I should receive a confirmation message indicating my account has been created.

2. **Username Availability:**
   - Given that I am on the registration page,
   - When I enter a username that is not already taken,
   - Then the system should accept the username,
   - And no error message should be displayed regarding username availability.

3. **Password Strength:**
   - Given that I am on the registration page,
   - When I enter a password,
   - Then the system should enforce password strength requirements (e.g., minimum length, use of uppercase and lowercase letters, numbers, and special characters),
   - And I should receive feedback on the strength of my password.

4. **Password Confirmation:**
   - Given that I am on the registration page,
   - When I enter the password confirmation,
   - Then the system compares the two making sure they match,
   - And I will receive feedback if they do not match.

# As a user, I should be able to log into my account

**Details:**
The user should be able to click the log-in button to log in to their account.

**Acceptance Criteria:**

1. **Valid Credentials:**
   - Given that I am on the login page,
   - When I enter a valid username and password,
   - Then I should be logged into my account successfully,
   - And redirected to the home page.

2. **Invalid Username:**
   - Given that I am on the login page,
   - When I enter an invalid username and a valid password,
   - Then I should see an error message indicating that the username is not recognized,
   - And I should remain on the login page.

3. **Invalid Password:**
   - Given that I am on the login page,
   - When I enter a valid username and an invalid password,
   - Then I should see an error message indicating that the password is incorrect,
   - And I should remain on the login page.

4. **Empty Fields:**
   - Given that I am on the login page,
   - When I attempt to log in without entering any credentials,
   - Then I should see error messages indicating that both username and password are required,
   - And I should remain on the login page.

# As a user, I should be able to access my friend's timelines

**Details**
I should be able to see my friend's posts on my dashboard.

**Acceptance Criteria**

1. **Friend's Posts on Dashboard:**
   - Given that I am logged into my account,
   - And I have friends on the platform,
   - When I access my dashboard,
   - And I should see posts from my friends prominently displayed.

2. **Unfriending:**
   - Given that I am friends with another user,
   - When I unfriend that user,
   - Then their posts should no longer appear on my dashboard,
   - And I should no longer see updates from that user on my dashboard.

3. ** Post Interactivity: **
   - Given that I see a post from a friend on my dashboard,
   - When I interact with a post (like, dislike, comment, favorite, share),
   - Then it will be on that specific post,
   - And the interaction should be reflected on both my and my friend's 
     timelines.

# As a user, I should be able to compose, edit, and delete status posts on my timeline.

**Details:** 
User should be able to create posts for their statuses. This includes being able to create, edit, and delete these status posts located on their timeline.

**Acceptance Criteria:**

1. **Compose a Status Post:**
   - Given that I am logged into my account,
   - When I navigate to my timeline or status update section,
   - Then I should see a "Create Post" button.
   - And when I click on the button,
   - Then I should be presented with a text area or input field to compose a new 
     status post.

2. **Post Content**
   - Given that I am composing a new status post,
   - When I enter text, images, or multimedia content,
   - Then the system should support a reasonable limit for the length of the 
     text,
   - And the multimedia content should be uploaded and displayed appropriately.

3. **Edit Status Post:**
   - Given that I have previously posted a status,
   - When I view the post on my timeline,
   - Then I should see an "Edit" option or icon.
   - And when I click on the "Edit" option,
   - Then I should be able to modify the content of the status post.
   - And after editing, the updated content should be reflected on my timeline.

4. **Delete Status Post:**
   - Given that I have previously posted a status,
   - When I view the post on my timeline,
   - Then I should see a "Delete" option or icon.
   - And when I click on the "Delete" option,
   - Then I should be prompted to confirm the deletion.
   - And upon confirmation, the post should be permanently removed from my 
     timeline.

5. **Timestamps:**
   - Given that I am viewing my timeline,
   - When I see a status post,
   - Then I should see a timestamp indicating when the post was published.

6. **Confirmation for Deletion:**
   - Given that I am deleting a status post,
   - When I click on the "Delete" option,
   - Then I should receive a confirmation prompt to prevent accidental 
     deletions.

# As a user, I should be able to interact with my friends. 

**Details:**
The user should be able to control being friends with this friend. There needs to be a way for the user to remove friends and send friend requests.

**Acceptance Criteria:**

1. **Friend List:**
   - Given that I am logged into my account,
   - When I navigate to my profile or dashboard,
   - Then I should see a list of my friends.
   - And the list should display their profile pictures and usernames.

2. **Send Friend Requests:**
   - Given that I am on the platform,
   - When I visit another user's profile,
   - Then I should see an option to send a friend request.
   - And the other user should see the friend request.

3. **Withdraw Friend Requests:**
   - Given that I am logged into my account,
   - When I navigate to my profile or dashboard,
   - Then I should see an option to withdraw a friend request.
   - And the other user should not see the friend request.

4. **Accept/Reject Friend Requests:**
   - Given that I received a friend request,
   - When I navigate to my notifications or friend requests section,
   - Then I should see pending friend requests.
   - And I should have the option to accept or reject each request.

5. **Unfriend Users:**
   - Given that I am viewing my friend list,
   - When I click on a friend's profile,
   - Then I should see an option to unfriend them.
   - And upon confirmation, the friend should be removed from my friend list.

# As a user, I should be able to comment on my friend's post

**Details:**
The user should be able to like comments on their friend's post

**Acceptance Criteria:**

1. **View Friend's Post:**
   - Given that I am logged into my account,
   - When I navigate to my dashboard or friend's profile,
   - Then I should see a post from my friend.

2. **Comment on Friend's Post:**
   - Given that I am viewing my friend's post,
   - When I click on the comment section or a "Comment" button,
   - Then I should see a text area or input field to compose a comment.
   - And I should be able to enter my comment.

3. **Post Comment:**
   - Given that I have composed a comment,
   - When I click on the "Post" or "Submit" button,
   - Then my comment should be immediately visible on my friend's post.

4. **Comment Visibility:**
   - Given that I have posted a comment,
   - When I refresh the page or revisit the post,
   - Then my comment should remain visible.
   - And the comment should be visible to others based on the post's privacy 
     settings.

5. **Delete Comment**
   - Given that I have posted a comment,
   - When I view the comment,
   - Then I should see an option to delete the comment.
   - And when I click on the "Delete" option,
   - Then I should be prompted to confirm the deletion.
   - And upon confirmation, the comment should be immediately removed.

# As a user, I should be able to share my friend's posts

**Details:**
The user should be able to share their friend's posts and submit them in their posts. It would be something like retweeting on Twitter or facebook's share system

**Acceptance Criteria:**

1. **View Friend's Post:**
   - Given that I am logged into my account,
   - When I navigate to my dashboard or friend's profile,
   - Then I should see a post from my friend.

2. **Share Friend's Post:**
   - Given that I am viewing my friend's post,
   - When I click on the "Share" option or a "Share" button,
   - Then I should see options to share the post on my timeline or in other 
    specified locations.

3. **Mention Friends in Shared Posts:**
   - Given that I am customizing a shared post,
   - When I mention a friend's username preceded by a symbol (e.g., @),
   - Then my friend can be visited through that link of the shared post.

# As a user, I want to see a home page for the social media platform|

**Details:**
Every social media platform has a home page. The home page should have everything the other platforms have.

**Acceptance Criteria:**

1. **Login to Access Dashboard:**
   - Given that I am on the HomePage,
   - When I enter my credentials and log in,
   - Then I should be redirected to the dashboard upon successful 
     authentication.

2. **Create an account**
   - Given that I am on the HomePage,
   - When I enter my credentials to create an account,
   - Then I should be redirected to the dashboard upon successful 
     authentication.

# As a user, I want to be able to view a login page

**Details:**
All social media platforms have login pages that prompt the user to either log in or create an account. This is crucial to have for our app to flow properly.

**Acceptance Criteria:**

1. **Viewable Login screen**
   - Given I click login on the HomePage,
   - Then I am redirected to the Login screen.

# As a user, I want to be able to view my profile page.

**Details:**
The user should be able to view their profile page. Their profile page should display all of the information that was put in when registered such as their first and last name, and birthday.

**Acceptance Criteria:**

1. **Viewable Profile Page**
   - Given I am logged in,
   - Then I am able to view all of my information that is viewed to other users.

# As a user, I want to view my timeline/status on my dashboard

**Details**
Having the ability to view timelines/posts is crucial for the platform. This will be the most important part of the app. This is where the posts and statuses will be displayed.

**Acceptance Criteria:**

1. **Viewable timeline**
   - Given I am logged in,
   - Then I am able to see all of my friend's posts on my timeline

# As a user, I want to be able to view the create account page

**Details:**
There needs to be a page where the user can navigate if they do not already have an account created. It needs to have everything that is needed for other modern social media apps.

** Acceptance Criteria:**

1. **Viewable timeline**
   - Given I am logged in,
   - Then I can view the Create Account Page.

# As a user, I should be able to log in and be authenticated if I enter the correct credentials

**see User log in story....**

# As a user, I want to be able to upload an image for my profile picture

**Details:**
There needs to be some personalization for each account. Allowing profile pictures will solve this problem. It will have further features as well.

**Acceptance Criteria:**

1. **Access Profile Settings:**
   - Given that I am logged into my account,
   - When I navigate to my profile or account settings,
   - Then there should be an option to manage my profile picture.

2. **Upload Profile Picture:**
   - Given that I am in the profile picture management section,
   - When I click on the "Upload" or "Change" button,
   - Then I should be able to select an image file from my device.

3. **Save Profile Picture:**
   - Given that I am satisfied with the selected or edited image,
   - When I click on the "Save" or "Update" button,
   - Then the profile picture should be updated and immediately visible on my 
     profile.

4. **Default Profile Picture**
   - Given that I haven't uploaded a custom profile picture,
   - When I view my profile,
   - Then I should see a default or placeholder profile picture.

# As a User, I want to be able to edit my information on the profile page

**Details:**
The user needs to be able to edit their information on the profile page. This will make it so they can change their name, email, and password

**Acceptance Criteria:**

1. **Access Profile Editing:**
   - Given that I am logged into my account,
   - When I navigate to my profile or account settings,
   - Then there should be an option to edit my profile information.

2. **Edit Personal Information:**
   - Given that I am in the profile editing section,
   - When I click on the "Edit" or "Update" button next to personal information 
     (e.g., name, bio),
   - Then I should be able to modify the information in the corresponding 
     fields.

3. **Default Information:**
   - Given that I haven't entered certain information,
   - When others view my profile,
   - Then they should see default or placeholder text for missing information.

4. **Change Profile Picture from Editing Section:**
   - Given that I am editing my profile information,
   - When I want to change my profile picture,
   - Then there should be an option or link to access the profile picture 
     upload/editing functionality.

# As a user, I should be able to like my friend's post

**Details:**
The user should be able to like their friend's posts

**Acceptance Criteria:**

1. **View Friend's Post:**
   - Given that I am logged into my account,
   - When I navigate to my dashboard or friend's profile,
   - Then I should see a post from my friend.

2. **Like Friend's Post:**
   - Given that I am viewing my friend's post,
   - When I click on the "Like" button or a similar reaction option,
   - Then my like should be immediately reflected on the post.

3. **Like Count:**
   - Given that I have liked my friend's post,
   - When I view the post,
   - Then I should see an updated like count indicating the total number of 
     likes on the post.

4. **Unlike Post:**
   - Given that I have liked my friend's post,
   - When I click on the "Unlike" button or a similar option,
   - Then my like should be removed from the post.
   - And the like count should be updated accordingly.

# As a user, I want to be able to deny friend requests. 

**View Friend request user story...**

# As a user, I want to be able to dislike posts

**Details:**
I want to be able to dislike the post to show disapproval.

**Accpetance Criteria:**

1. **View Post:**
   - Given that I am logged into my account,
   - When I navigate to my dashboard or a friend's profile,
   - Then I should see a list of posts.

2. **Dislike Post:**
   - Given that I am viewing a post,
   - When I click on the "Dislike" or similar reaction option,
   - Then my dislike should be immediately reflected on the post.

3. **Dislike Count:**
   - Given that I have disliked a post,
   - When I view the post,
   - Then I should see an updated dislike count indicating the total number of 
     dislikes on the post.

4. **Remove Dislike:**
   - Given that I have disliked a post,
   - When I click on the "Remove Dislike" or a similar option,
   - Then my dislike should be removed from the post.
   - the dislike count should be updated accordingly.

# As a User, I want to have a maximum character limit for the posts and limit the type of files upon posting. 

**Details:**
The user needs to be able to have a max character limit for the posts and limit the type of files upon posting. This makes the system run smoother and does not mess with the styling or break the website.

**Acceptance Criteria:**

1. **Character Counter Display**
   - Given that I am composing a post,
   - When I start typing,
   - Then there should be a visible character counter that dynamically updates 
     as I type.

2. **Max Character Limit:**
   - Given that I am composing a post,
   - When I reach the maximum character limit,
   - Then I should not be able to type any additional characters.
   - And the character counter should indicate that the limit has been reached.

# As a user, I want to bookmark different posts and have them stored in my "saved"

**Details:**
The saved functionality needs to work for the usage of user's saved posts

**Acceptance Criteria:**

1. **Bookmark Button:**
   - Given that I am logged into my account,
   - When I view a post,
   - Then there should be a "Bookmark" or "Save" button associated with the 
     post.

2. **Remove from Bookmarks:**
   - Given that I am viewing my bookmarked posts,
   - When I click on an option to "Remove from Bookmarks" or a similar action,
   - Then the post should be removed from my saved list.
   - And I should receive a confirmation that the post has been removed.

3. **View Bookmarked Posts:**
   - Given that I am logged into my account,
   - When I navigate to a dedicated "Saved" or "Bookmarks" section,
   - Then I should see a list of posts that I have bookmarked.

# Test case for Login/Registration

1. **Login:**
   - Do the Steps for login
     - Test for Fail/Success


2. **Register**
   - Do the steps of registering
     - Test for Fail/Success

# Test Case for sending, accepting, rejecting, and withdrawing friend requests.

1. **Sending**
   - Do the steps for sending requests
     - Test for Fail/Success 

2. **Accepting**
   - Do the steps for accepting requests
     - Tests for Fail/Success

3. **Rejecting**
   - Do the steps for rejecting requests
     - Tests for Fail/Success

4. **Withdrawing**
   - Do the steps for withdrawing requests
     - Tests for Fail/Success







