### **User Story 1: Login**
As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

1. Will the user enter a username or an email address to login?
* User will login with an email 

2. What routes should we use for login?
* The user will login at the ```/login``` route

3. Where should the user be redirected after login?
* The user will be redirected to the home page with a new session.

4. What happens if the user doesn't exist yet?
* Redirect to the signup page. 

5. What happens if the user enters the wrong password?
* Display the message "Login failed for the provided username and password"

6. Should this story include allowing a user to reset their password?
* No; could be a future feature.

7. Should logging in use session-based or use token-based authentication?
* Session-based authentifiication. 

8. How long should the user session last?
*  --- minutes of inactivity or the window is closed.

9. How can I log out?
* Once the user is logged in, there will be a logout button in the navbar that will end the session.

### **User Story 2: Register**
As an unauthorized user, I want to be able to register as a user for Asuana via a form, so that I can log in.

1. What information are we collecting from the user?
* We are collecting the first name, last name, email, profile photo and password.

2. What does the UX look like? What does the form look like? How simple is it?
* A simple form 

3. Where should the user be redirected after signup?
* User should be redirected to the user home page with a logged-in session.

4. What happens if the user has signed up previously? (what makes a user unique?)
* The user would not be allowed to use an existing email.

5. What are the password requirements?
* Must have one special character, one digit, one capital letter, and one lowercase letter, and be at least 7 characters long.

6. What happens if the user's password isn't strong enough?
* Display a message that indicates the password does not fulfill the strength requirements.

7. Do we need a confirmation email?
* Not for MVP.

8. What routes should we use for sign up?
* ```/signup```

9. What data do we need to store?
* First name, last name, email, profile photo, bio and hashed password.

