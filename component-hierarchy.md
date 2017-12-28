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
  * `PlayingSong` + `PlayingSongContainer`

## `Search`
  * `MainPage`
  * `InnerContent`
  * `Sidebar` 
  * `PlayingSong` + `PlayingSongContainer`
  * `SongList` + `SongListItem`
  * `ArtistList` + `ArtistListItem`
  * `PlaylistList` + `PlaylistListItem`
  * `AlbumList` + `AlbumListItem`
  * `SearchNavBar`
  * `InnerSearch` + `InnerSearchContainer`
  
## `Collection`
  * `MainPage`
  * `InnerContent`
  * `Sidebar` 
  * `PlayingSong` + `PlayingSongContainer`
  * `CollectionNavBar`

## Other
  * `playlistForm` + `playlistFormContainer`
  * `addToPlaylistForm` + `addToPlaylistFormContainer`