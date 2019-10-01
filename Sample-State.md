{  
  entities: {  
    playlists: {  
      1: {  
        id: 1,  
        title: "bluebirds like blueberries", 
        authorId: 11,  
      },  
      2: {  
        id: 2,  
        title: "bluebirds also like blue potatoes",  
        authorId: 25,  
      },  
      3: {  
        id: 3,  
        title: "bluebirds are more like fruit",  
        authorId: 11,  
      }  
    },  
   songs: {  
      1: {  
        id: 1,  
        title: "bluebirds like blueberries", 
        authorId: 11,  
      },  
      2: {  
        id: 2,  
        title: "bluebirds also like blue potatoes",  
        authorId: 25,  
      },  
      3: {  
        id: 3,  
        title: "bluebirds are more like fruit",  
        authorId: 11,  
      }  
    },
    users: {  
      11: {  
        id: 11,  
        username: "blue_macaw",  
        authoredPlaylistIds: [1, 3],         
      },
      25: {  
        id: 25,  
        username: "blue_toucan",  
        authoredPlaylistIds: [2],  
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"  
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
    chirpForm: ["Playlist title cannot be blank],  
  },  
  session: { currentUserId: 4 }  
}