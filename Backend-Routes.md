This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

---

Authentication  
A user can sign up, log in, or restore their session.

- POST /api/session – Log in a user  
- GET /api/session – Get current user  
- POST /api/users – Sign up a user  

---

Mixes  
A logged-in user may create, update, or delete their own Mixes. Any user can view a Mix’s details or list of Mixes.

- GET /api/mixes – Get all mixes  
- GET /api/mixes/current – Get current user's mixes  
- GET /api/mixes/:mixId – Get details of a mix  
- POST /api/mixes – Create a new mix  
- PUT /api/mixes/:mixId – Edit a mix  
- DELETE /api/mixes/:mixId – Delete a mix  
- POST /api/mixes/:mixId/song – Add a song to a mix  
- DELETE /api/mixes/:mixId/songs/:songId – Remove a song from a mix  

---

Reviews  
A logged-in user can write, edit, or delete reviews of songs. Users can also view reviews or react to them.

- GET /api/users/:userId/reviews – Get all reviews by a user  
- GET /api/reviews/:reviewId – Get review details  
- POST /api/reviews – Create a new review  
- PUT /api/reviews/:reviewId – Edit a review  
- DELETE /api/reviews/:reviewId – Delete a review  

---

Reactions  
A logged-in user can react to reviews with emoji-based feedback. Reactions are added/removed without redirect.

- POST /api/reactions – Add a reaction to a review  
- DELETE /api/reactions/:reactionId – Remove a reaction  

---

Follows  
Logged-in users can follow or unfollow other users.

- POST /api/follows – Follow a user  
- DELETE /api/follows/:followId – Unfollow a user  

---

Images  
A logged-in user may remove images from their own Mixes or Reviews.

- DELETE /api/mixes/:mixId/images – Delete a mix image  
- DELETE /api/reviews/:reviewId/images – Delete a review image  
