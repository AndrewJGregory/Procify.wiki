```

{
  entities: {

    songs: {
      1: {
        id: 1,
        title: "44 bars",
        artistIds: [11],
        albumId: 12,
        userId: 3,
        length: '3:56',
      },

      2: {
        id: 2,
        title: "rockstar",
        artistIds: [44, 2],
        albumId: null,
        userId: 5,
        length: '3:38',
      },

      3: {
        id: 3,
        title: "juicy",
        artistIds: [502, 1, 222],
        albumId: 3,
        userId: 14,
        length: '2:34',
      },
    },

    playlists: {
      11: {
        id: 11,
        title: "chill",
        songIds: [5, 3, 2, 100, 45],
        userId: 1,
      },

      53: {
        id: 53,
        title: "gym",
        songIds: [],
        userId: 5,
      }
    },

    artists: {
      205: {
        id: 205,
        songIds: [5, 1, 50, 2],
        albumIds: [56, 2, 4],
      },

      2: {
        id: 2,
        songIds: [5, 2],
        albumIds: [20]
      },
    },

    albums: {
      6: {
        id: 6,
        songIds: [5, 6, 1, 22, 521],
        artistId: 111,
      }
    },
  },

  ui: {
    loading: true/false,
  },

  errors: {
    sessionErrors: ["Incorrect username/password combination"],
    songErrors: ["Song title cannot be blank"],
    playlistErrors: ['Playlist title cannot be blank'],
  },

  session: {
    id: 51,
    username: "block_my_proc",
  },

  playingSong {
    songId: 123,
  },

  queue {
    songIds: [5, 15, 22, 10],
  },
}

```
