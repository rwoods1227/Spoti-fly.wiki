No idea how to format this with indents and no bullet points in markdown


{  
&nbsp;&nbsp;&nbsp;entities: {  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; playlists: {  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1: {  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  id: 1,  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;title: "Running from Bluebirds",  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;songList: [2, 4, 7],  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;authorId: 11,  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},  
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
      },  
      25: {  
        id: 25,  
        username: "Sincada",  
        authoredPlaylistIds: [2],  
      }  
    },  
    follows: {   
      10: {  
        followerId: 11,  
        playlistId: 1,  
      },  
      11: {  
        followerId: 25,  
       playlistId: 1,  
      },  
      12: {    
        followerId: 25,  
        playlistId: 3,  
      },  
    }  
  },  
  ui: {  
    loading: true/false  
  }, 
  errors: {  
    login: ["Incorrect username/password combination"],  
    playlistForm: ["Playlist title cannot be blank],  
  },  
  session: { currentUserId: 4 }  
}