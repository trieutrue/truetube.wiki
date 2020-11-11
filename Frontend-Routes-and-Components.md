## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users` - returns users information of uploaded videos and for the Search feature
* `POST /api/users` - account creation

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `videos`
* `GET /api/videos` - returns relevant videos (filtered by data/params)
* `GET /api/videos/:id` - returns a video
* `POST /api/videos` - upload a video
* `PATCH /api/videos/:id` - update a video's info
* `DELETE /api/video/:id` - delete a video


### `comments`
* `GET /api/videos/:video_id/comments` - return comments from the associated video
* `POST /api/videos/:video_id/comments` - create a comment for the associated video
* `PATCH /api/comments/:id` - edit a comment
* `DELETE /api/comments/:id` - delete a comment

### `likes`
* `POST /api/videos/:video_id/likes` - like or dislike a video
* `DELETE /api/videos/:video_id/likes` - delete a like or dislike