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


### `Songs`
| column name | data type | details                             |
|-------------|-----------|-------------------------------------|
| id          | integer   | not null, primary key               |
| title       | string    | not null                            |
| artist      | string    | not null                            |
| type        | string    | not null, values: 'album', 'song'   |
| image_url   | string    |                                     |
| created_at  | datetime  |                                     |
| updated_at  | datetime  |                                     |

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
| song_id     | integer   | not null, foreign key               |
| title       | string    | not null                  |
| description | text      |                           |
| created_at  | datetime  |                           |
| updated_at  | datetime  |                           |

`* user_id references users table`
`* song_id references songs table`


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


