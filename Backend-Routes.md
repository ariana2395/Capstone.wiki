# Authentication  
A user can sign up, log in, or restore their session

`* POST /api/session  `
`* GET /api/session `
`* POST /api/users  `



# Mixes  
A logged in user may create, edit or delete Mixes. They can view details of Mixes 

`* GET /api/mixes  `
`* GET /api/mixes/current  `
`* GET /api/mixes/:mixId `
`* POST /api/mixes  `
`* PUT /api/mixes/:mixId`
`* DELETE /api/mixes/:mixId  `
`* POST /api/mixes/:mixId/song  `
`* DELETE /api/mixes/:mixId/songs/:songId `


# Reviews  
Logged in user can create, edit and delete song/ album reviews. You can also view review details

`* GET /api/users/:userId/reviews`
`* GET /api/reviews/:reviewId `
`* POST /api/reviews`
`* PUT /api/reviews/:reviewId `
`* DELETE /api/reviews/:reviewId `


# Reactions  
A logged-in user can react to reviews without causing refresh/redirect

`* POST /api/reactions`
`* DELETE /api/reactions/:reactionId `


# Follows  
Logged in users can follow or unfollow other users

`* POST /api/follows`
`* DELETE /api/follows/:followId  `

# Images  
Logged in users may delete review and mix images

`* DELETE /api/mixes/:mixId/images `
`* DELETE /api/reviews/:reviewId/images `
