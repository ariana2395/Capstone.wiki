# Auth
Handles user authentication, including login and signup.

POST /api/login – Log in an existing user

POST /api/signup – Sign up a new user

# Records
Logged-in users can log albums/songs with a score and review. They can also update or delete their own Records.

GET /api/records/:id – Get full details of a specific Record

POST /api/records – Create a new Record

PATCH /api/records/:id – Edit a Record (owner only)

DELETE /api/records/:id – Delete a Record (owner only)

# Reactions
Logged-in users can react to a Record using emojis like “like,” “fire,” “lol,” etc.

POST /api/records/:id/reactions – Add a reaction to a Record

DELETE /api/records/:id/reactions – Remove a reaction from a Record

Reposts
Logged-in users can repost someone else's Record to their feed.

POST /api/records/:id/reposts – Repost a Record

DELETE /api/records/:id/reposts – Remove your repost

User Profiles
Displays a user’s profile, including Records, Mixes, and follow status.

GET /api/users/:id – Get profile info for a user

Follows
Logged-in users can follow or unfollow other users.

POST /api/follows/:id – Follow a user

DELETE /api/follows/:id – Unfollow a user

Mixes
Logged-in users can create and manage curated lists of songs (Mixes).

POST /api/mixes – Create a new Mix

GET /api/mixes/:id – Get details of a Mix

PATCH /api/mixes/:id – Edit a Mix (owner only)

DELETE /api/mixes/:id – Delete a Mix (owner only)

POST /api/mixes/:id/records – Add a Record to a Mix

DELETE /api/mixes/:id/records/:recordId – Remove a Record from a Mix