# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns all of the user in my database information this includes username, email, and image 
+ `GET /api/users/:id` - returns information about user with said id
+ `POST /api/users` - sign up
+ `PATCH /api/users/:id/edit` - edit user info

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `tracks`
+ `GET /api/tracks` - returns all songs but only title, length, and likes
+ `GET /api/tracks/:id` - returns song including the data associated with the actual mp3 file
+ `POST /api/songs` - creates a song
+ `PATCH /api/songs/:id` - edits a song but only title and description
+ `DELETE /api/songs/:id` - removes a song

### `likes`
+ `POST /api/songs/:song_id/likes` - like a song
+ `DELETE /api/songs/:song_id/likes` - unlike a song

### `comments`
+ `POST /api/songs/:song_id/comments` - create a comment

### `follows`
+ `POST /api/users/:song_id/likes` - follow a user
+ `DELETE /api/users/:song_id/likes` - unfollow a user