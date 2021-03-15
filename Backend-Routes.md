# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users/:id` - returns profile page of the user
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `videos`
+ `GET /api/videos` - returns all videos
+ `GET /api/videos/:id` - returns a video
+ `POST /api/videos/:id` - creates a video
+ `PATCH /api/videos/:id` - edits a video
+ `GET /api/users/:id/videos` - returns videos uploaded by specific user
+ `DELETE /api/videos/:id` - remove/delete a video

### `comments`
+ `GET /api/videos/:video_id/comments` - return comments of the video
+ `POST /api/videos/:video_id/comments` - create a comment on the video
+ `DELETE /api/comments/:id` - remove/delete a comment
+ `PATCH /api/comments/:id` - edit a comment

### `likes`
+ `POST /api/videos/:video_id/like` - like a video
+ `POST /api/videos/:video_id/unlike` - unlike a video
+ `POST /api/videos/:video_id/dislike` - dislike a video
+ `POST /api/videos/:video_id/undislike` - undislike a video