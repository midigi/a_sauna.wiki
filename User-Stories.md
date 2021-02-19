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
* Session-based authentication. 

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

8. What data do we need to store?
* First name, last name, email, profile photo, bio and hashed password.

### User Story 3: Projects
As an authorized user I want to be able to create a project that will have a list of tasks to complete by a certain date and with team members. 

1. Where on the site can I create a project and where will it be visible?
* The user home page will have a create project button, and they will be visible from the home page. 

2. How many projects can a user have?
* As many as they want to make. 

3. Can projects be deleted?
* They can be deleted.

4. Can there be multiple owners of a project?
* There can only be one. 

5. What features can members of the project access?
* They can create tasks, set status and set priority of tasks. 

6. What features can the owner access?
* They can invite members, remove members, in addition to the privilege's of regular members.

### User Story 4: Tasks
1. What are the features of a tasks? 
* Tasks have a status, name, due date, priority, description, and an assignee. 

2. Can tasks be edited or deleted?
* Tasks can be edited and deleted. 

### User Story 5: Profile Page
1. What is on a profile page?
* The profile page will have the user's recent projects, tasks due soon, name, email, biography section, profile picture, the ability to create new projects and tasks from the profile page, and the ability to activate dark mode.

2. Can a user edit information on their profile page?
* Yes the user information is completely customizable.

3. Can a user view another user's profile page?
* Yes user's can view profile pages that are not their own.

4. Can I delete my profile page?
* No user's can only edit their profile page.

