## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + `Current page`
    + `music bar`

The following routes, defined in `App`, will render components between `NavBar` and `music bar`.

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/users`
  + `UserIndex`
    + `UserIndexItem`
+ `/users/:userId`
  + `UserDetail`
+ `/users/:userId/songs` 
  + `UsersSong`
    + `UsersSongItem`
+ `/songs/:id`
  `SongDetail`
+ `/songs`
  + `SongIndex`
    + `SongIndexItem`
+ `/songs/new`
  + `SongForm`
+ `/songs/:songsId/edit`
  + `SongForm`