# -----UNDER CONSTRUCTION-----

# Login

As an unauthorized user, I want to be able to login to the website via /login, so that I can access my private information.

### Questions

- Will the user enter a username or an email address to login?

  - User will login via username or email.

- What routes will we use for login?

  - User will login via /login route

- Where should the user be redirected after login?

  - User will be redirected to /home

- Will we allow OAuth authentication via a third party?

  - Not at this moment, perhaps in a later release.

- What happens if the user doesn't exist yet?

  - Display the message "Invalid Login, please try again."

- Should log in use session-based or use token-based authentication?

  - TBD

- Will a user be able to reset their password?
  - No, a user will not be able to reset their password right now.

### Acceptance Criteria

Given that I'm a logged-out user and I'm on the /login route:

There will be a form with e-mail, username and password fields.  
Upon filling out form with valid credentials and submitting, I will be redirected to the homepage at the / route.

Given that I am a logged-in user when I refresh the homepage at the / route
Then I will still be logged in

Given that I am a logged-out user when I try to publish a project at the /create route
Then I will be prompted to login or sign up.

When I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button  
Then at the top of the form, I will see a red message "Invalid Login, please try again."

# Sign up

As an unauthorized user, I want to be able to sign up for the website via /signup, so that I may access Instructables.

### Questions

- Will the user enter a username and an email address to sign up?

  - Yes a user will enter a username and an email address to sign up.

- Will we confirm their password during sign up?

  - Yes the user will be prompted to confirm their password.

- What routes should we use for sign up?

  - We will use /signup for the route

- Where should the user be redirected after sign up?

  - User will be redirected to the homepage at the / route.

- What happens if the user with the username or email already exists?

  - An error will be displayed to the user and they will be prompted to try again

- What happens if the user enters the wrong password confirmation?
  - An error will be displayed to the user and they will be prompted to try again

### Acceptance Criteria

Given that I'm a user who has not signed up yet and when I'm on the /signup route  
Then there will be a sign up form with an email, username, and password field, and a "Sign Up" button to submit the form.

When I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Sign Up" button  
Then at the top of the form, I will see a red message that tells the user that the email or username already exists.

When I try to fill out the form with a password shorter than 6 characters and press Enter or press the "Sign Up" button  
Then at the top of the form, I will see a red message that tells the user that the password must be at least 6 characters long.

When I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button  
Then I will be redirected to the home page at the / route.

Given that I am a user that just signed up, when I refresh the homepage at the / route
Then I will still be logged in

# Logout

As a logged-in user, I want to logout via a button on the profile drop-down on the navigation bar.

### Questions

- What page will the user be sent to after being logged out?

  - The user will be redirected to the home page at the / route.

- Where will the logout button be located?

  - The logout button will be located in the profile drop-down on the navbar.

- Will there be a feature that will log an inactive user out of the application?
  - We will not be implementing an auto logout feature for inactive users at this time.

### Acceptance Criteria

Given that I am a Logged in user when I attempt to log out  
Then I will be redirected to home page at the / route as a logged out user

# Discover Projects

As a logged-in or logged-out user, I want to be able to see a list of featured projects organized by category.

### Questions

- Will the users need to sign in to view the projects?

  - No, a user can view the projects without being logged in.

- Will the Projects be organized by category?

  - Yes, the Projects will be organized by category

- How many projects will the home page display?

  - There will be four projects displayed from each category.

- Will the home page show how many favorites a project has?

  - Yes, the user will see how many favorites a project has on the home page.

- Will a logged-in user be able to view other users' instructables?
  - Yes, a logged-in user can view other users' instructables but cannot edit them.

### Acceptance Criteria

Given that I am a logged-in user, I want to interact with the project feed on the home page.

As a user I want the feed to update with new projects

As a user I want to be able to filter the projects by category

As a user I want to be able to see the comments and favorites associated with each project in the feed

Given that I am a Logged in user I want to interact with projects.

As a logged-in user I want to be able to view projects, sorted by category so that I can click on the projects to be redirected to that /instructables/:id page

As a user I want to be able to view all the instructables that I have tried so that I can can comment on them.

# Your Instructables

As a logged-in user, I want to create a new instructable.

### Questions

- Will a logged-in a user be able to post an instructable?

  - Yes, a logged-in user will be able to post an instructable.

- Can a logged-in user post an instructable without an image?

  - No, an instructable must contain at least one image in it's introduction.

- Can a logged-in user post an instructable without any keywords?

  - No, an instructable must have at least two keywords.

- Can a logged-in user post an instructable without a category?

  - No, an instructable must have a category.

- Can a logged-in user post an instructable with any old title?

  - An instructable's title must be unique.

- Will a logged-in user be able to preview their instructable before posting?

  - Yes, A user will be able to preview an instructable before posting.

- Will a logged-in user be able to edit their past instructables?

  - Yes, a logged-in user will be able to edit their instructables.

- Will a user need to sign in to view their instructables?

  - Yes, in order to view their instructables, a user must log in.

### Acceptance Criteria

As a logged-in user, I want to be able to post a new instructable.

As a logged-in user, I want to be able to keep track of and view my currently posted projects so that I can edit my work.

# Favorites

### Questions

- Will a logged-in user be able to favorite projects so as to find them later?

  - Yes, a logged-in user can favorite projects and access them in their profile drop-down.

- Will a logged-in user be able to un-favorite projects to remove them from their favorites list?
  - Yes, a logged-in user can un-favorite projects so as to remove them from their favorites list.

### Acceptance Criteria

Given that I am a Logged in user I want to be able to "favorite" a project.

As a logged-in user I want to be able to view all the projects that I have favorited so that I can keep track of projects I'm interested in.

As a logged-in user I want to be able to click on every project on my favorites list to be redirected to the instructables page so that I can try making it or comment on that instructable.

As a logged-in user I want to be able to un-favorite a project so as to remove it from my favorites list.

# Project Comments

As a logged-in user, I want to be able to view/post comments on the hottest projects so that I can feel accomplished after I've tried making the projects.

### Questions

- Where will users be able to view comments?

  - Users will be able to view comments on a project's page.

- Can a user create comments?

  - Yes a user can create comments, but they must be logged in to do so.

- Can a user delete comments?

  - Yes a user can delete their own comments, but they must be logged in to do so.

- Will there be a max length for a comment?

  - No, a user can write a whole 500 page essay if they wish.

- Can a user leave multiple comments for a single project?

  - Yes, a user can leave multiple comments for a single project.

- Can a logged-in user upvote a comment?

  - Yes, a logged-in user can upvote a comment, but only once per comment.

- In what order will comments be displayed on the projects?
  - Comments will be ordered by upvotes, the comments with most upvotes at the top.
    If no comments on a project have upvotes, they will be ordered by most recent.

### Acceptance Criteria

Given that I am a Logged in user I want to interact with project comments

As a user I want to be able to view comments
As a user I want to be able to create new comments
As a user I want to be able to delete my own comments
As a user I want to be able to upvote a comment.
As a user I want to be able to view upvotes on a comment.

# Filter Projects By Categories

As a logged-in user, I want to be able to filter projects by category, so I can find projects I'm interested in.

### Questions

- Will the projects on the home page be organized by category?

  - Yes, the projects on the home page will be organized by category.

- Will a user be able to search for projects by category?

  - Yes, a user will be able to select a category from a drop-down and view projects in that category.

- Will there be a separate page for each category of project?

  - No, when a user selects a category, the projects page will only show projects in that category.

- Will a user be able to follow certain categories?

  - As a bonus feature, possibly. Check back next week.

- Will projects be suggested for a user based on their favorite projects?
  - No, but there will be featured projects.

# Search By Keywords

As a user, I want to be able to search for projects by keyword.

### Questions

- What is the purpose of keywords?

  - Keywords allow users to add an extra level of specificity to their projects.

- Who adds keywords?

  - The users add at least two keywords to each project they've posted.

- How many keywords could a project have?

  - A minimum of two, beyond that, the sky's the limit!

- Can a user search for projects by keyword?

  - Yes, a user can search for projects by keyword.

- How are the keywords stored?
  - Keywords are stored in Caleb's brain.

### Acceptance Criteria

Given that I am a logged-in user I want to interact with keywords

As a User I want to be able to add keywords to a project so that I can make the subject or interest more clear

As a user I want to be able to create a new keyword to add to a project ??

As a user I want to be able to look through other keywords that have been used before so that I can look through a list of keywords that have been used to tag a project

As a user I want to be able to edit my projects keywords so that I can update the keywords
