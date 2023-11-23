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

2. ** Send Friend Requests:**
   - Given that I am on the platform,
   - When I visit another user's profile,
   - Then I should see an option to send a friend request.
   - And the other user should see the friend request.

3. ** Withdraw Friend Requests:**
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

