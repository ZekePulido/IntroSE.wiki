# Login Test:

1. **Test login view**
   - Tests the login view to make sure everything is viewable fine.
   - Asserts that the status code returned is 200.

2. **Tests valid login**
   - Tests the login with valid credentials.
   - Asserts that the status code returned is 302.

3. **Tests invalid login**
   - Tests the login with invalid credentials.
   - Asserts that the status code returned is 200.

# Register Test:

1. **Test register view**
   - Tests the register view to make sure everything is viewable fine.
   - Asserts that the status code returned is 200.

2. **Test valid register**
   - Tests the register with valid credentials.
   - Asserts that the status code returned is 302.

3. **Test invalid register**
   - Tests the register with invalid credentials.
   - Asserts that the status code returned is 200.

# PostInteractions Test:

1. **Test like**
   - Tests the like function.
   - Asserts that the status code returned is 302.

2. **Test dislike**
   - Tests the dislike function.
   - Asserts that the status code returned is 302.

3. **Test favorite**
   - Tests the favorite function.
   - Asserts that the status code returned is 302.

4. **Test comment for both friend and nonfriend**
   - Tests the comment function.
   - Asserts that the status code returned is 302.

5. **Test share for both friend and nonfriend**
   - Tests the share function.
   - Asserts that the status code returned is 302.

# FriendRequests Test:

1. **Test send a friend request**
   - Tests for sending friend request function.
   - Asserts that the status request is 302.

2. **Test accept a friend request**
   - Tests for accepting friend request function.
   - Asserts that the status request is 302.

3. **Test reject friend request**
   - Tests for rejecting friend request function.
   - Asserts that the status request is 302.

4. **Test withdraw friend request**
   - Tests for withdrawing friend request function.
   - Asserts that the status request is 302.

# Post Test: