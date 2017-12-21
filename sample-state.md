```

{
  entities: {

    songs: {
      1: {
        id: 1,
        title: "44 bars",
        artist_ids: [11],
        album_id: 12,
        user_id: 3,
        length: '3:56',
      },

      2: {
        id: 2,
        title: "rockstar",
        artist_ids: [44, 2],
        album_id: null,
        user_id: 5,
        length: '3:38',
      },

      3: {
        id: 3,
        title: "juicy",
        artist_ids: [502, 1, 222],
        album_id: 3,
        user_id: 14,
        length: '2:34',
      },
    },

    playlists: {
      11: {
        id: 11,
        title: "chill",
        song_ids: [5, 3, 2, 100, 45],
        user_id: 1,
      },

      53: {
        id: 53,
        title: "gym",
        song_ids: [],
        user_id: 5,
      }
    },

    artists: {
      205: {
        id: 205,
        song_ids: [5, 1, 50, 2],
        album_ids: [56, 2, 4],
      },

      2: {
        id: 2,
        song_ids: [5, 2],
        album_ids: [20]
      },
    },

    albums: {
      6: {
        id: 6,
        song_ids: [5, 6, 1, 22, 521],
        artist_id: 111,
      }
    },
  },

  ui: {
    loading: true/false,
  },

  errors: {
    login: ["Incorrect username/password combination"],
    songForm: ["Song title cannot be blank"],
    playlistForm: ['Playlist title cannot be blank'],
  },

  session: {
    id: 51,
    username: "block_my_proc",
  },

  playingSong {
    song_id: 123,
  },

  queue {
    song_ids: [5, 15, 22, 10],
  },
}

```