# Backend Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.
***

## Songs
* ```GET /api/song/:id``` returns specific song based on Id.
* ```post /api/song/:id``` uploads a specific song using AWS.


*** 
# Bonus

## Artists
* ```GET /api/artist/:id``` returns specific artist based on Id.

## Albums
* ```GET /api/album/:id``` returns specific album based on Id.

## Playlist
* ```POST /api/playlist_songs``` adds a specific song to a playlist.
* ```DELETE /api/playlist_song/:playlist_song_id``` removes a specific song from a specific playlist.

## Likes
* ```POST /api/song/:song_id/likes``` adds a like to a song and adds song to a liked page.
* ```DELETE /api/song/:song_id/likes``` deletes a like from a song and removes from liked page.

