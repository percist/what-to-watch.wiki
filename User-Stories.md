# Login

As a **user**, I want to be able to login to the website via a form, so that I can access my private information.

## Questions for Developing Acceptance Criteria

- Will the user enter a username or an email address to login?
 User will login via email and password

- What routes should we use for login?
User will login via /login route

- Where should the user be redirected after login?
User will be redirected to the / homepage.

- Will we allow OAuth authentication via a third party?
Not yet -- maybe in a future story.

- What happens if the user doesn't exist yet?
Display the message Invalid Username or Password.

- What happens if the user enters the wrong password?
Display the message Invalid Username or Password.

- Should this story include allowing a user to reset their password?
Not yet -- maybe in a future story

- Should logging in use session-based or use token-based authentication?
We will use session-based authentication for now.


## Acceptance criteria
1. Given that I'm a logged-out user and

When I'm on the /login route
Then there will be a login form with an email and password field and a "Login" button to submit the form.

When I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
Then at the top of the form, I will see a red message saying Invalid Username or Password.

When I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
Then at the top of the form, I will see a red message saying Invalid Username or Password.

When I try to fill out the form with a valid email and password and press press Enter or press the "Login" button
Then I will be redirected to the homepage at the / route.

2. Given that I am a logged-in user

When I refresh the homepage at the / route
Then I will still be logged in

3. Given that I am a logged-out user
When I try to navigate to the homepage at the / route
Then I will be redirected to the /login route


User Story 2: Sign Up
As an unauthorized user, I want to be able to sign up for the website via a signup form, so that I can access this awesome website.

Questions for Developing Acceptance Criteria
How long should the user session last?
What information are we collecting from the user?
What does the UX like? What does the form look like? How simple is it?
Where should the user be redirected after signup?
What happens if the user has signed up previously? (what makes a user unique?)
What are the password requirements?
What happens if the user's password isn't strong enough?
Are we allowing sign up via OAuth?
Do we need a confirmation email?
What routes should we use for sign up?

### Acceptance Criteria

**Given** that I'm a user who has not signed up yet and

   - **When** I'm on the `/signup` route
      - **Then** there will be a signup form with an email, username, and password
     field and a "Sign Up" button to submit the form.

   - **When** I try to fill out the form with an email or username that already
   exists with a valid password and press Enter or press the "Sign Up" button
      - **Then** at the top of the form, I will see a red message
     `User with that email or username already exists.`

   - **When** I try to fill out the form with a password shorter than 6 characters
   and press Enter or press the "Sign Up" button
      - **Then** at the top of the form, I will see a red message
     `Password must be at least 6 characters long.`

   - **When** I try to fill out the form with a valid email, username, and
   password and press Enter or press the "Sign Up" button
      - **Then** I will be redirected to the homepage at the `/` route.

**Given** that I am a user that just signed up
   - **When** I refresh the homepage at the `/` route
      - **Then** I will still be logged in

## Demo User

As a **first-time user who just wants to demo What-To-Watch**, I want to **be able to
try out the site with a demo user login via a single button click on the login
and signup form**, so that I can **access What-To-Watch without having to go through
the trouble of creating a new account**.

## View our Watchlist
As a **logged-in user**, I want to add movies to my watchlist so that I can remember what I want to watch or what I have already watched.

**Given** that I am a logged-in user,

- Add movies to my watchlist so that I can remember what I want to watch or what I have already watched.
- **When** I want to view my have-watched and want-to-watch watchlists, 
   - **then** I will click on the Watchlist links in a navbar/sidebar



## Edit our Watchlist
As a **logged-in user**, I want to edit the movies in my Watchlist so that I can remove, or change the status of a movie in my Watchlist so that the Watchlist is adaptable and feels responsive.
- Edit the movies in my Watchlist so that I can remove, or change the status of a movie in my Watchlist so that the Watchlist is adaptable and feels responsive. 

**Given** that I am a logged-in user,
   - **When** I want to add a movie to my Watchlist from the `Movies` page
      - **Then** I click `Add to Watchlist` and select `Want to Watch` or `Have Watched`
       -_Does the `Want to Watch` or `Have Watched` button appear on the `Movies` page with the `Add to Watchlist` button or is the user redirected to the `Watchlist` page where the movie has those two buttons? i.e. can a movie be added to the watchlist without specifying want or have watched_
   - **When** I want to change a movie's Watchlist status from `Want to Watch` to `Have Watched` 
      - **Then** I toggle the status and select `Have Watched`
   - **When** I want to remove a movie from my Watchlist entirely
      - **Then** I select `Remove from Watchlist` 
       -_Does this remove any reviews a user has made of the movie_




## Review a Movie
As a **logged-in user** I want to leave a review for a movie that I have seen, so that I can let other users know how I felt about the movie.
- leave a review for a movie that I have seen, so that I can let other users know how I felt about the movie

**Given** that I am a logged-in user,
   - **When** I want to add a text review to a movie I have seen
      - **Then** on that movie's page I click `Write a Review`
       -_Is a user able to write a review for a movie without adding it to their watchlist?_


## Update a review
As a **logged-in user** I want to edit an already written review so that I can amend spelling errors and extend upon what I have already written.

**Given** that I am a logged-in user,
   - **When** I want to edit my review, 
      - **Then** I click the `edit` button next to my review
**Given** that I am a logged-in user,
   - **When** I want to save the changes I've made to my written review,
      - **Then** I click `Save` on the Review editor page


## Delete a review

As a **logged-in user** I want to remove a review I have written so that I can reserve the right to change my mind, or if I have written the review in the wrong place

**Given** that I am a logged-in user who has written a review,
   - **When** I want to delete that review,
      - **Then** I click the `delete` button next to my review


## Rate a Movie

As a **logged-in user** I want to rate a movie using a 1 - 5 star based system, so that I can influence the the movie's overall rating and affect it's current standing.

**Given** that I am a logged-in user,
   - **When** I want to give a movie a star rating, 
      - **Then** I will be able to click between 1 and 5 stars on the Movie page

   - **When** I want to see a movie's aggregated Star Rating,
      - **Then** I will see the movie's average Star Rating on that Movie's page


When a user first logs in what is their logged-in user homepage?

- Their watchlist
- Display 'Welcome Username'
- Display movies they've rated













## Logout

As a **logged-in user**, I want to **logout via a button on the navigation
bar**, so that I can **hide my account information to the rest of the users
on this device**.

**Given** that I am a logged-in user,
   - **When** I want to log-out
      - **Then** I click `Logout` 
