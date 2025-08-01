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
This page displays the ten most recent Records (album or song logs). If the logged-in user owns the Record, they can edit or delete it

* GET /
* POST /records/:id/reactions
* DELETE /records/:id/reactions
* POST /records/:id/reposts
* DELETE /records/:id/reposts

## /records/new
`New Record page`
This page displays a form where a logged-in user can log/ record a new album or song with review and score
* POST /records

## /records/:id
`Record detail page`
This page displays an individual Record with its full review details. Logged-in users can react to it. If the logged-in user owns the Record, they can edit or delete it.
* GET /records/:id
* DELETE /records/:id
* PATCH /records/:id
* POST /records/:id/reactions
* DELETE /records/:id/reactions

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
* POST /mixes/:id/records
* DELETE /mixes/:id/records/:recordId

