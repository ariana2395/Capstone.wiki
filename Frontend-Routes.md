# User Facing Routes
## /login
`Log in page`
displays log in form
* GET /login
* POST /login

## /signup
`Sign up page`
displays sign up form
* GET /signup
* POST /signup

## /
This page displays the ten most recent Reviews (album or song logs). If the logged-in user owns the Review, they can edit or delete it

* GET /
* POST /reviews/:id/reactions
* DELETE /reviews/:id/reactions
* POST /reviews/:id/reposts
* DELETE /reviews/:id/reposts

## /reviews/new
`New Record page`
This page displays a form where a logged-in user can review a new album or song 
* POST /reviews

## /reviews/:id
`Review detail page`
this page displays an individual Record with its full review details. Logged-in users can react to it. If the logged-in user owns the Review, they can edit or delete it.
* GET /reviews/:id
* DELETE /reviews/:id
* PATCH /reviews/:id
* POST /reviews/:id/reactions
* DELETE /reviews/:id/reactions

## /users/:id
`User profile page`
This page displays a users avatar, username, bio, Records and Mixes. If another user is logged in, option to follow/unfollow is displayed
* GET /users/:id
* POST /follows:id
* DELETE /follows/:id

## /mixes/new
`New Mix page`
This page displays the form to create a new song list/ mix
* POST /mixes

## /mixes/:id
`Mix detail page`
This page displays the details of a song list/ mix, like the name, description and list of songs. If the logged in user owns the list they may edit or delete it
* GET /mixes/:id
* PATCH /mixes/:id
* DELETE /mixes/:id
* POST /mixes/:id/song
* DELETE /mixes/:id/reviews/:songid

