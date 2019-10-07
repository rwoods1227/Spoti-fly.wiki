
# Backend Routes
## HTML
* `GET / StaticPagesController#root`    
## API Endpoints
### `users`
* `GET /api/users` - returns the user information of displayed playlists and for the User Search feature
* `POST /api/users` - sign up   
### `session`   
* `POST /api/session` - log in
* `DELETE /api/session` - log out   
### `songs`   
* `GET /api/songs` - returns relevant songs (filtered by data/params)
* `GET /api/songs/:id` - returns song  
### `playlists`   
* `GET /api/playlists` - returns relevant playlists (filtered by data/params) (maybe will decide about the filter )
* `GET /api/playlists/:id` - returns playlist
* `POST /api/playlists` - creates a playlist
* `PATCH /api/playlists/:id` - edit a playlist
* `DELETE /api/playlists/:id` - remove a playlist   
### `follows`
* `POST /api/:followable_type/:followable_id/follows` - follow a followable type
* `DELETE /api/:followable_type/:followable_id/follows` - unlike a chirp   

Note: follows can only be created and destroyed and are polymorphic and nested 