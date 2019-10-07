## Frontend Routes
Our components are organized as follows:   

* 'Root'
   * `App`
     * `NavBar`(maybe friend activity on other nav as a bonus)
     * (main component goes here)
     * `Footer`(music player always rendered)    


The following routes, defined in App, will render components between NavBar and Footer.   

* `/`
   * `Home/Entry`   
* `/login`
  *   `SessionForm`   
* `/signup`
   * `SessionForm`   
* `/feed` (fine for now, maybe choose more descriptive name later)
    * `PlaylistIndex`
    * `PlaylistIndexItem`   
* `/users/:userId`
   * `ProfileComponent`
   * `PlaylistIndex`
      * `PlaylistIndexItem`   
* `/playlists/new`
   * `PlaylistForm`   
* `/playlists/:playlistId`
   * `PlaylistShow`   
* `/playlists/:playlistId/edit`
   * `PlaylistForm`
* `/songs`(filtered)
   * `SongsIndex`
* `/songs/:songId`
   * `SongShow`