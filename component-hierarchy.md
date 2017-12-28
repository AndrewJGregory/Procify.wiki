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
  
## `InnerSearch`
  * All or one of the following will be displayed depending on the URL:
    * `SongList` + `SongListItem`
    * `ArtistList` + `ArtistListItem`
    * `PlaylistList` + `PlaylistListItem`
    * `AlbumList` + `AlbumListItem`

## `Collection`
  * `MainPage`
  * `InnerContent`
  * `Sidebar` 
  * `PlayingSong` + `PlayingSongContainer`
  * `CollectionNavBar`
  * `InnerCollection` + `InnerCollectionContainer`

## `InnerCollection`
  * One of the following will be displayed depending on the URL:
    * `SongList` + `SongListItem`
    * `ArtistList` + `ArtistListItem`
    * `PlaylistList` + `PlaylistListItem`
    * `AlbumList` + `AlbumListItem`

## Other
  * `playlistForm` + `playlistFormContainer`
  * `addToPlaylistForm` + `addToPlaylistFormContainer`