```js
{  
  entities: {  
    playlists: {  
      1: {  
        id: 1,  
        title: "Running from Bluebirds",  
        songList: [2, 4, 7],  
        authorId: 11,  
      },  
      2: {  
        id: 2,  
        title: "The Buzz",  
        songList:: [10, 17],  
        authorId: 25,  
      },  
      3: {  
        id: 3,  
        title: "XO-skeleton's greatest hits",  
        songList: [27, 41],  
        authorId: 11,  
      }  
    },  
   songs: {  
      1: {  
        id: 1,  
        title: "bluebirds like blueberries", 
        artist:"The LadyBugs",  
      },  
      2: {  
        id: 2,  
        title: "bluebirds also like blue potatoes",  
        artist: "Praying-Mantis",  
      },  
      3: {  
        id: 3,  
        title: "bluebirds are more like fruit",  
        artist: "Bug-Boys",  
      }  
    },  
    users: {   
      11: {  
        id: 11,  
        username: "DragonAmongstFlies",  
        authoredPlaylistIds: [1, 3], 
        followedUserIds: [1,25],
        followedPlaylistIds: [2]       
      },  
      25: {  
        id: 25,  
        username: "Sincada",  
        authoredPlaylistIds: [2], 
        followedUserIds: [1,25],
        followedPlaylistIds: [7,19] 
      }  
    }  
  },  
  ui: {  
    loading: true/false,
    activeSong: Current_Song
  }, 
  errors: {  
    login: ["Incorrect username/password combination"],  
    playlistForm: ["Playlist title cannot be blank],  
  },  
  session: { currentUserId: 4 }  
}
```