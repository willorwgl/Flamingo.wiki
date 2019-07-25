
# User:
| column_name     | data_type | details/validations       |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | indexed, unique           | ( either or )
| phone           | string    | indexed                   |
| dob             | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

# Profile: 

| column_name     | data_type | details/validations            |
|-----------------|-----------|--------------------------------|
| profile_picture | binary    |                                |
| cover_image     | binary    |                                |
| user_id         | integer   | not null, indexed, foreign key |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |

# Workplace

| column_name | data_type | details/validations            |
|-------------|-----------|--------------------------------|
| company     | string    | not null                       |
| position    | string    |                                |
| city_town   | string    |                                |
| description | text      |                                |
| user_id     | integer   | not null, indexed, foreign key |

# Education

| column_name    | data_type | details/validations            |
|----------------|-----------|--------------------------------|
| school         | string    | not null                       |
| description    | text      |                                |
| user_id        | integer   | not null, indexed, foreign key |


# Friends Join Table

| column_name | data_type | details/validations            |
|-------------|-----------|--------------------------------|
| user_id     | integer   | not null, indexed, foreign key |
| friend_id   | integer   | not null, indexed, foreign key |
| id          | integer   | not null, primary key          |

# Post

| column_name | data_type | details/validations            |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| body        | text      |                                |
| body_image  | binary    |                                |
| author_id   | integer   | not null, indexed, foreign key |
| user_id     | integer   | not null, indexed, foreign key | ( the user that the wall belongs to)
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

# Comment 

| column_name       | data_type | details/validations            |
|-------------------|-----------|--------------------------------|
| id                | integer   | not null, primary key          |
| body              | string    | not null                       |
| post_id           | integer   | not null, indexed, foreign key |
| user_id           | integer   | not null, indexed, foreign key |
| parent_comment_id | integer   |                                |
| created_at        | datetime  | not null                       |
| updated_at        | datetime  | not null                       |

# post_like

| column_name | data_type | details/validations            |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| post_id     | integer   | not null, indexed, foreign key |
| type        | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

# comment like
| column_name | data_type | details/validations            |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| comment_id  | integer   | not null, indexed, foreign key |
| type        | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |