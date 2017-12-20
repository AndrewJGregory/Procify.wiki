# React Component Hierarchy
## Functional Component Hierarchy
Root
<ul>
<li>App</li>
<li>MainPage</li>
</ul>

## Session
`SessionFormContainer` + `SessionForm`
State: errors.login

## Dashboard
`PlaylistList` + `PlaylistListItem`, state: users[:id] (to find playlists for specific user), playlists[:title]
<br></br>
`MainContent`
<br></br>
`UserList` + `UserListItem`, state: users
<br></br>
`SongList` + `SongListItem`, state: songs
<br></br>
`SearchForm` + `SearchPage`, state: users, songs, artists, playlists
<br></br>
`PlayingSong`, state: songs
<br></br>

## Search Page
`SongList` + `SongListItem`, state: songs that match searchTerm
<br></br>
`ArtistList` + `ArtistListItem`, state: artists that match searchTerm
<br></br>
`UserList` + `UserListItem`, state: users that match searchTerm
<br></br>
`PlaylistList` + PlaylistListItem`, state: playlists that match searchTerm
<br></br>