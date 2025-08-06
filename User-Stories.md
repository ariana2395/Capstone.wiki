# User Stories

# Signup
I am able to input my information into a sign up form, if I input invalid information I will get errors telling me what to correct. If I fill it out completely, I will be logged in

# Login
I can input my email and password to access the site. If I input invalid information, the site should inform me of what validations are incorrect. It should log me in once I input correct credentials

# Demo User
In the same area where I would find the log in or sign up options, I should find a Demo User button that will allow me to log in as a registers user so that I can test the sites functionality without having to log in

# Log Out
While on any page I should be able to quickly access a log out button that will log me out as a registered user

# Reviews
* As a logged out user, I am able to still view reviews for songs and albums created by other users. 
* As a logged in user, I am able to create a new review using a review form. The form should allow for the user to search for the song/ album they are reviewing. They can then add their rating and a short optional review. 
* While logged in I am able to click an edit button that allows me to make changes to my own reviews only, like change the rating
* Logged in users are able to delete reviews they own

> * PATCH /reviews/:id
> * GET /reviews/:id
> * DELETE /reviews/:id
> * POST /reviews


# Mixes
* Logged out users are able to browse and view mixes created by other users
* Logged in users are able to create their own Mixes using a form that allows them to search for songs to add, add a title and description to the Mix
* While logged in I am able to click on an Edit button to make changes like removing or adding songs, changing title or description to Mixes I previously made
* I can delete my Mixes while logged in

> * GET /mixes/:id
> * PATCH /mixes/:id
> * DELETE /mixes/:id
> * POST /mixes


# Reactions
As a logged in user only I am able to add a reaction to reviews added by other users, there is a selection of reactions the user can choose from such as like, love, dislike, etc
I can also remove a reaction I already posted

> * POST /reviews/:id/reactions
> * DELETE /reviews/:id/reactions

# Followers
When I am logged in, the follow button will appear next to users I dont already follow. If i am not logged in the button will not appear. If I already follow the user the button will instead say unfollow

> * POST /follows:id
> * DELETE /follows/:id

