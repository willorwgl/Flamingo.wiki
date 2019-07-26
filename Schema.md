
# Users:
| column_name     | data_type | details/validations       |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| first name      | string    | not null                  |
| last name       | string    | not null                  |
| email           | string    | not null, indexed, unique | 
| phone           | string    | indexed                   |
| dob             | string    | not null                  |
| gender          | string    | not null                  | (male/female/unspecified)
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on email, unique: true
* index on session_token, unique: true


# Friends Join Table

| column_name | data_type | details/validations            |
|-------------|-----------|--------------------------------|
| user_id     | integer   | not null, indexed, foreign key |
| status      | boolean   | not null                       |
| friend_id   | integer   | not null, indexed, foreign key |
| id          | integer   | not null, primary key          |

* index on user_id
* index on friend_id
* user_id references users
* friend_id references users

# Posts

| column_name | data_type | details/validations            |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| body        | text      | not null                       |
| author_id   | integer   | not null, indexed, foreign key | 
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on author_id
* author_id references users

# Posts and Walls Join Table

| column_name | data_type | details/validations            |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| author_id   | integer   | not null, indexed, foreign key | 
| wall_id     | integer   | indexed, foreign key           | 
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on author_id
* index on wall_id
* author_id references users
* wall_id references users


# Comments 

| column_name       | data_type | details/validations            |
|-------------------|-----------|--------------------------------|
| id                | integer   | not null, primary key          |
| body              | string    | not null                       |
| post_id           | integer   | not null, indexed, foreign key |
| user_id           | integer   | not null, indexed, foreign key |
| parent_comment_id | integer   | indexed, foreign key           |
| created_at        | datetime  | not null                       |
| updated_at        | datetime  | not null                       |

* index on post_id
* index on user_id
* index on parent_comment_id
* post_id references posts
* user_id references users
* parent_comment_id references comments


# Likes

| column_name | data_type | details/validations            |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| post_id     | integer   | not null, indexed, foreign key |
| type        | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on post_id
* index on user_id
* post_id references posts
* user_id references users

# Bonus

# Workplace

| column_name | data_type | details/validations            |
|-------------|-----------|--------------------------------|
| company     | string    | not null                       |
| position    | string    |                                |
| city_town   | string    |                                |
| description | text      |                                |
| user_id     | integer   | not null, indexed, foreign key |

* index on user_id
* user_id references users

# Education

| column_name    | data_type | details/validations            |
|----------------|-----------|--------------------------------|
| school         | string    | not null                       |
| description    | text      |                                |
| user_id        | integer   | not null, indexed, foreign key |

* index on user_id
* user_id references users

---------------------- please ignore ---------------------------
# Profile: 

| column_name     | data_type | details/validations            |
|-----------------|-----------|--------------------------------|
| profile_picture | binary    |                                |
| cover_image     | binary    |                                |
| user_id         | integer   | not null, indexed, foreign key |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |