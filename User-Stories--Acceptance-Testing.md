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
