### `Users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null                  |
| email           | string    | not null, unique          |
| hashed_password | string    | not null                  |
| avatar_url      | string    |                           |
| bio             | text      |                           |
| created_at      | datetime  |                           |
| updated_at      | datetime  |                           |


### `Mix Songs`
| column name | data type | details                             |
|-------------|-----------|-------------------------------------|
| id          | integer   | not null, primary key               |
| mix_id      | integer   | not null                            |
| spotify_uri | varchar   | not null                            |
| created_at  | datetime  |                                     |
| updated_at  | datetime  |                                     |
`* mix_id references mixes table`
 

### `Reviews`
| column name | data type | details                             |
|-------------|-----------|-------------------------------------|
| id          | integer   | not null, primary key               |
| user_id     | integer   | not null, foreign key               |
| spotify_uri | varchar   | not null, foreign key               |
| rating      | integer   | scale 1–10                          |
| review      | text      |                                     |
| created_at  | datetime  |                                     |
| updated_at  | datetime  |                                     |

`* user_id references users table`
`* song_id references songs table`



### `Mixes`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | integer   | not null, foreign key     |
| title       | string    | not null                  |
| description | text      |                           |
| created_at  | datetime  |                           |
| updated_at  | datetime  |                           |

`* user_id references users table`


### `Follows`
| column name  | data type | details                   |
|--------------|-----------|---------------------------|
| id           | integer   | not null, primary key     |
| follower_id  | integer   | not null, foreign key     |
| followed_id  | integer   | not null, foreign key     |
| created_at   | datetime  |                           |
| updated_at   | datetime  |                           |

`* follower_id references users table`

`* followed_id references users table`

### `Reactions`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | integer   | not null, foreign key     |
| review_id   | integer   | not null, foreign key     |
| type        | string    | not null, e.g. 'like'     |
| created_at  | datetime  |                           |

`* user_id references users table`

`* review_id references review table`



<img width="1191" height="530" alt="SongScribed (4)" src="https://github.com/user-attachments/assets/2af7235c-d72d-412f-9106-441d4b7e6cbd" />


