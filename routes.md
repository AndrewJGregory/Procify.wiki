# Procify Routes

## Frontend Routes
* `/` - landing page: login, signup, guest demo buttons
* `/login`
* `/signup`
* `/browse/featured`
* `/browse/genres`
* `/browse/newreleases`
* `/collection/playlists`
* `/collection/songs`
* `/collection/artists`
* `/collection/albums`
* `/users/:id` - shows all public playlists by user
* `/users/:id/playlists/new` - create new playlist
* `/users/:userId/playlists/:playlistId` - specific playlist by user
* `/albums/:albumId` - includes all songs on that album
* `/songs/:songId` - includes author info
* `/artists/:artistId` - includes all songs and albums by artist
* `/search/results/:searchTerm` - displays artists, albums, songs, playlists matching searchTerm
* `/search/playlists/:searchTerm` - displays playlists matching :searchTerm
* `/search/songs/:searchTerm` - displays songs matching :searchTerm
* `/search/albums/:searchTerm` - displays albums matching :searchTerm
* `/search/artists/:searchTerm` - displays artists matching :searchTerm

## API Endpoints
### `users`
* `GET /api/users` - user show page info (albums, playlists, songs)
* `POST /api/users` - sign up

### `songs`
* `GET /api/songs/:id` - returns song
* `GET /api/songs` - get song info

### `playlists`
* `POST /api/playlists/` - create new playlist
* `DELETE /api/playlists/:id` - remove playlist
* `GET /api/playlists/:id` - returns playlist with all songs
* `PATCH /api/playlists/:id` - edit playlist info: will need to send songId in params
* `GET /api/playlists` - get all playlists (to populate dashboard with sample playlists)

### `albums`
* `GET /api/albums` - get all album names to populate the new song form
* `GET /api/albums/:id` - all songs on that album