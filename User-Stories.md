# User Stories
## Login

As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

### Questions
- Will the user enter a username or an email address to login?
    - User will login via email and password
- What routes should we use for login?
    - User will login via / route
- Where should the user be redirected after login?
    - User will be redirected to the /homepage
- Will we allow OAuth authentication via a third party?
    - Not yet -- maybe in a future story
- What happens if the user doesn't exist yet?
    - Display the message Invalid Login :( please try again.
- What happens if the user enters the wrong password?
    - Display the message Invalid Login :( please try again.
- Should this story include allowing a user to reset their password?
    - Not yet -- maybe in a future story
- Should logging in use session-based or use token-based authentication?
    - We will use token-based auth for now

### Acceptance Criteria
1. Given that I'm a logged-out user and
    - When I'm on any route
    - Then there will be a login button that will pop up the form with an email and password field and a "Login" button to submit the form.
2. When I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
    - Then at the top of the form, I will see a red message Invalid Login :( please try again.
3. When I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
    - Then at the top of the form, I will see a red message Invalid Login :( please try again.
4. When I try to fill out the form with a valid email and password and press Enter or press the "Login" button
    - Then I will be redirected to the homepage at the / route.
5. Given that I am a logged-in user
    - When I refresh the homepage at the / route
    - Then I will still be logged in
6. Given that I am a logged-out user
    - When I try to navigate to the homepage at the / route
    - Then I will be redirected to the / route

## Signup

#### As an unauthorized user, I want to be able to sign up for the website via a signup form, so that I can access Discordance.

### Questions
- Will the user enter a username and an email address to signup?
- Will we confirm their password during signup?
- What routes should we use for signup?
- Where should the user be redirected after signup?
- Will we allow OAuth authentication via a third party?
- What happens if the user with the username or email already exists?
- What happens if the user enters the wrong password confirmation?

### Acceptance Criteria
1.  Given that I'm a user who has not signed up yet and
    - When I'm on the /signup route
    - Then there will be a signup form with an email, username, and password field and a "Sign Up" button to submit the form.
2. When I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Sign Up" button
     - Then at the top of the form, I will see a red message User with that email or username already exists.
3. When I try to fill out the form with a password shorter than 6 characters and press Enter or press the "Sign Up" button
     - Then at the top of the form, I will see a red message Password must be at least 6 characters long.
4. When I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button
    - Then I will be redirected to the homepage at the / route.
5. Given that I am a user that just signed up
    - When I refresh the homepage at the / route
    - Then I will still be logged in


## Demo User
As a first-time user who just wants to demo Discordance, I want to be able to try out the site with a demo user login via a single button click on the login and signup form, so that I can access Discordance without having to go through the trouble of creating a new account.

### Questions 
- Can demo users view servers and channels that they are members of? 
- Should the demo user be able to discover new servers that they aren't members of?
- Should the demo users be able to post messages in channels? 

### Acceptance Criteria
- When I choose the demo user option
        - Then I will be redirected to the Home page with login "demo"
        - I will be logged in as a demo user
- Given that I am a demo user
    - Then I will be able to access and view pre-populated servers and channels.
    - Them I will be able to discover new servers on the Home Page.
    - Then I will be able to post persisting messages under the name "demo".
    - Then I will have all features of a logged-in user under "demo".

## Logout

As a logged-in user, I want to log out via a button on the navigation bar so that I can hide my account information from the rest of the users on this device.

### Questions
- Can someone access my information after I am logged out?
### Acceptance Criteria
- When I click the logout button
    - Account information is hidden from the browser
    - Remove the session login status
    - Redirect to login/home page


## Servers

As a user, when I access the home page there is a populated list of servers. I want to be able to click on a Server and be taken to a page containing details, channels, and messages for the Server.

### Questions
- What happens when I click on a Server?
    - I am redirected to a channel on the server's page servers/:id/:channel_id
- How do we populate without an API?
    - We will create information through another source (ie discord) and seed the database by hand.

<!---
your comment goes here
and here




- What will the details page contain?
    - spot detail will be: title, description, price, availability, location, and reviews.
    - Spot reviews will be below the spot details.
- How will the search function work.
    - Users will be able to enter a string into the header's search bar and have a page containing matching titles returned.
### Acceptance Criteria
- Given that I am a logged-in user and I click on a spot from the home page
    - I will be taken to the spot's details page that will also contain a button to add the spot to my favorite spots.
    - spot detail will be: title, description, price, availability, location, and reviews.
    - spot reviews will be below the spot details.
    - Layout will be similar to Airbnb.
- Given that I am a public or logged in user
    - When I enter a search string, matching titles will be returned on the same page.
    - The layout of the page will match the layout of the home page.

## Bookings
As a logged-in user, I want to access my previous Bookings so that I can keep track of all spots visited.
As a logged-in user, I want to access any available spot and be able to book it on a specific date.
As a logged-in user, I want to access my Favorite spots list.

### Questions
- What happens when I click on my bookings? 
   - I am redirected to my bookings page where you'll find a list of the user's previous bookings.
- What happens when I book a spot?
   - The booking is submitted to the host that posts the specified spot.
- What happens when I add a spot to my favorite spot list?
   - That action will add the specified spot to the user favorite spots list.

### Acceptance Criteria
- Given that I am a logged-in user
    - When I navigate to the /bookings route
    - Then I will be shown a list of all my current, previous, and future bookings
- Given that I am on the booking page
    - When I click on my current bookings
    - Then I will be shown all the current bookings
- Given that I am on the booking page 
    - When I cancel a booking from the user current bookings
    - Then that booking is no longer listed under current bookings
- Give that I am on the homepage  
    - When I add a spot to a Favorites
    - Then that spot will be added


## Spots Search
As a user, I want to be able to search spots so that I can keep track of the spots I want to book and want to book. 
### Questions
- How will this function be performed?
    - Through AJAX/Javascript fetch request 
- What will the different search filters? 
    - Location, Availability, Price, and Google Maps on search 
- How will the Spots Search be related to the user status booking? 
    - These statuses will be made into the user booking page and cannot be added by multiple users at the same date

### Acceptance Criteria
- Given that, I'm a logged-out user and
    - When I'm on the / route
    - Then there won't be an option to change the status of a booking
- When I change the status of a booking, 
    - Then that change will be stored in the database 
- When I add a spot already book to my favorite spots  
    - Then my spot will be kept on both favorites spots and bookings


## Reviews
As a logged-in user, I will be able to post a review on any spot visited and have it persist on the database.
### Questions
- Will the reviews be loaded asynchronously with AJAX or will it require a reload of the page?
- Will a user be able to delete/edit a comment? 
- Will there be any constraints on our review (max characters amount?)
- Will there be a Textarea input available on the book page or will I need to be redirected to a different page to fill out a review?




Acceptance Criteria
- When I am directed to the page of a specific spot
    - I will see a Textarea input to add a review, with a button to submit my review
- When I submit my review
    - My review will persist under that spot
- When I edit a review
    -  I will be placed into an editing Textarea to change my review
    -  My changes will persist on the review
- When I delete a review
    - The review will be removed from the spot on the DOM
    - The review will be destroyed in our database/status of deleted will be added(potential recovery)
### Acceptance Criteria 
- When I am directed to the page of a specific spot
    - I will see a Textarea input to add a review, with a button to submit my review
- When I submit my review
    - My review will persist under that spot
- When I edit a review
    -  I will be placed into an editing Textarea to change my review
    -  My changes will persist on the review
- When I delete a review
    - The review will be removed from the spot on the DOM
    - The review will be destroyed in our database/status of deleted will be added(potential recovery)



-->


***

[Home](./home)     -     [Feature List](./feature-list)        -      [Frontend Routes](./frontend-routes)     -     [Database Schema](./database-schema)




