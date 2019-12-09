# HTML
- `Get /` `StaticPagesController#root`
# API Endpoints
### session
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### users
- `POST /api/users` - sign up
- `GET /api/users` - get users info and profile
- `GET /api/users/:id` - get a user info and profile
- `PATCH /api/users/:id` - edit a user info and profile

### posts
- `GET /api/posts` - get most recent posts (for news feed)
- `POST /api/posts` - create a post
- `GET /api/posts/:id` - get a specific post (useful for viewing post that showed up on notifications)
- `PATCH /api/posts/:id` - edit a post
- `DELETE /api/posts/:id` - delete a post
- `GET /api/users/:user_id/posts` - get posts for a single user (for posts on user's wall)

### comments
- `POST /api/posts/:post_id/comments` - create a comment on a specific post
- `PATCH /api/posts/:post_id/comments/:id` - edit a comment on a specific post

### friends
- `GET /api/friends` - get friends
- `POST /api/fiends` - create a friend request
- `PATCH /api/friends/:id` - edit a friendship status
- `DELETE /api/fiends/:id` - delete a friend