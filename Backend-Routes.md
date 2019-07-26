# Html

Get / StaticPagesController#root

# Users 

* `Get /api/users/:id`    fetch a particular user
* `Get /api/users`        fetch all users
* `Post /api/users`       sign up
* `Patch /api/users/:id`  edit user
* `Delete /api/users/:id` delete user

# Session 

* `Post /api/session`  login
* `Delete /api/session` logout

# Friends


`Get /api/friends` fetch all friendships 

`Get /api/users/:id/friends` fetch all the friends of a user ( or have a selector in js to only select the friends of the current user from fetch all) 

work in progress ...


# Comments

* `Get /api/comments` fetch all comments
* `Get /api/:post_id/comments` fetch all the comments of a post

# Posts
* `Get /api/posts` fetch all posts
* `Get /api/:user_id/comments` fetch all the posts of a user

# Likes 

* `Get /api/posts` fetch all likes
* `Get /api/:id/likes` fetch all the likes of a post/comment