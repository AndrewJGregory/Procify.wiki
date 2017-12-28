# React Component Hierarchy
## Functional Component Hierarchy
Root
  * App
  * MainPage

## Session
  * `MainPage`
  * `SessionFormContainer` + `SessionForm`

## Dashboard
  * `MainPage`
  * `InnerContent`
  * `Sidebar` 
  * `PlayingSong`

## `Search`
  * `MainPage`
  * `InnerContent`
  * `Sidebar` 
  * `PlayingSong`
  * `SongList` + `SongListItem`
  * `ArtistList` + `ArtistListItem`
  * `PlaylistList` + `PlaylistListItem`
  * `AlbumList` + `AlbumListItem`
  * `SearchNavBar`
  * `InnerSearch`
  
## `Collection`
  * `MainPage`
  * `InnerContent`
  * `Sidebar` 
  * `PlayingSong`
  * `CollectionNavBar`

## Other
  * `playlistForm`
  * `addToPlaylistForm`