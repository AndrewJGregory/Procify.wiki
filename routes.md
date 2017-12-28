# Procify Routes

## Frontend Routes
* `/` - landing page: login, signup, guest demo buttons
* `/login`
* `/signup`
* `/browse`
  * `/featured`
  * `/genres`
  * `/newreleases`
* `/collection` - for the `currentUser`:
  * `/playlists`
  * `/songs`
  * `/artists`
  * `/albums`
* `/search`
  * `/results/:searchTerm` - displays artists, albums, songs, playlists matching searchTerm
  * `/playlists/:searchTerm` - displays playlists matching :searchTerm
  * `/songs/:searchTerm` - displays songs matching :searchTerm
  * `/albums/:searchTerm` - displays albums matching :searchTerm
  * `/artists/:searchTerm` - displays artists matching :searchTerm
* `/users/:id` - shows all public playlists by user
* `/users/:id/playlists/new` - create new playlist
* `/users/:userId/playlists/:playlistId` - specific playlist by user.
* `/albums/:albumId` - includes all songs on that album
* `/songs/:songId` - includes author info
* `/artists/:artistId` - includes all songs and albums by artist


## API Endpoints
### `users`
* `GET /api/users` - user show page info (albums, playlists, songs)
* `POST /api/users` - sign up

### `songs`
* `GET /api/songs/:id` - song name, artist names, album name

### `playlists`
* `POST /api/playlists/` - create new playlist
* `DELETE /api/playlists/:id` - remove playlist
* `GET /api/playlists/:id` - song names, lengths, artist names, album names
* `PATCH /api/playlists/:id` - edit playlist info: will need to send songId in params

### `albums`
* `GET /api/albums/:id` - all songs on that album (names and lengths), album's img_url

### `artists`
* `GET /api/artists/:id` - Top five songs by this artist by popularity (can be random for now), along with album's titles, img_urls