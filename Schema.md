
# User:
| column_name     | data_type | details/validations       |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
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
| current     | boolean   | not null                       |
| from_date   | date      |                                |
| to_date     | date      |                                |
| user_id     | integer   | not null, indexed, foreign key |

# College

| column_name    | data_type | details/validations            |
|----------------|-----------|--------------------------------|
| school         | string    | not null                       |
| from_date      | date      |                                |
| to_date        | date      |                                |
| graduated      | boolean   | not null                       | (graduated default)
| description    | text      |                                |
| concentration1 | string    |                                |
| concentration2 | string    |                                |
| concentration3 | string    |                                |
| attended_for   | boolean   | not null                       | (college default / graduate school) 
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