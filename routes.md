# Procify Routes

## Frontend Routes
* `/login`
* `/signup`
* `/dashboard` - home page (displaying playlists, friend list, song list - see wireframes)
* `/users/:userId` - user profile
* `/users/:id/playlists/new` - create new playlist
* `/users/:id/songs/new` - upload new song
* `/albums/:albumId` - includes all songs on that album
* `/songs/:songId` - includes author info
* `/artists/:artistId` - includes all songs and albums by artist

## API Endpoints
### `users`
* `GET /api/users` - user show page info (albums, playlists, songs)
* `POST /api/users` - sign up

### `songs`
* `POST /api/songs/` - create new song
* `DELETE /api/songs/:id` - remove song
* `GET /api/songs/:id` - returns song
* `PATCH /api/songs/:id` - edit song info
* `GET /api/songs` - get song info

### `playlists`
* `POST /api/playlists/` - create new playlist
* `DELETE /api/playlists/:id` - remove playlist
* `GET /api/playlists/:id` - returns playlist
* `PATCH /api/playlists/:id` - edit playlist info: will need to send songId in params
* `GET /api/playlists` - get all songs on playlist