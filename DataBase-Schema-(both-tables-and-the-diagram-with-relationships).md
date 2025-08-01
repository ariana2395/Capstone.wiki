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

`### Records`
| column name | data type | details                             |
|-------------|-----------|-------------------------------------|
| id          | integer   | not null, primary key               |
| user_id     | integer   | not null, foreign key               |
| title       | string    | not null                            |
| artist      | string    | not null                            |
| type        | string    | not null, values: 'album', 'song'   |
| rating      | integer   | scale 1–10                          |
| review      | text      |                                     |
| image_url   | string    |                                     |
| created_at  | datetime  |                                     |
| updated_at  | datetime  |                                     |

`* user_id references users table`

`### Mixes`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | integer   | not null, foreign key     |
| title       | string    | not null                  |
| description | text      |                           |
| created_at  | datetime  |                           |
| updated_at  | datetime  |                           |

`* user_id references users table`

`### Follows`
| column name  | data type | details                   |
|--------------|-----------|---------------------------|
| id           | integer   | not null, primary key     |
| follower_id  | integer   | not null, foreign key     |
| followed_id  | integer   | not null, foreign key     |
| created_at   | datetime  |                           |
| updated_at   | datetime  |                           |

`* follower_id references users table`

`* followed_id references users table`

`### Reactions`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | integer   | not null, foreign key     |
| record_id   | integer   | not null, foreign key     |
| type        | string    | not null, e.g. 'like'     |
| created_at  | datetime  |                           |

`* user_id references users table`

`* record_id references records table`



<img width="1099" height="712" alt="SongScribed (1)" src="https://github.com/user-attachments/assets/40c697f9-63f0-49cf-974f-6e2fab883e46" />
