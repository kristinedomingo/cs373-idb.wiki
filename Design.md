#RESTful API
sweetmusic.apiary.io

## Static Content
For Part 1 static content was required since the back-end and database were not yet required.  

Each request is a simple GET that will respond with exact content for specific (hard-coded) id's from Spotify.
This means that while this content is "static" it will reflect up to date information from Spotify's servers regarding the specific content with each new request.
These specific routes are used for the lists used in the Artists, Albums and Tracks tabs.

### GET Artists from Spotify
**/get_artists**<br>
This GET requests three specific artists from Spotify's Web API to use for Part 1's static content requirement.
The Artists are:
* Chet Faker - **2Q0MyH5YMI5HPQjFjlq5g3**
* Atlas Bound - **6107PIkQDuEUcdpZqSzQsu**
* Jack Ü - **1HxJeLhIuegM3KgvPn8sTa**

### GET Albums from Spotify
**/get_albums**<br>
This GET requests three specific albums from Spotify's Web API to use for Part 1's static content requirement.
The Albums are:
* 1998 Melbourne Edition - **11wzEOXFI1wgBHxKcsbacJ**
* Lullaby - **3vNsiDEAnZRleKelEgdet1**
* Skrillex and Diplo present Jack Ü - **6bfkwBrGYKJFk6Z4QVyjxd**

### GET Tracks from Spotify
**/get_tracks**<br>
This GET requests three specific tracks from Spotify's Web API to use for Part 1's static content requirement.
The Tracks are:
* Drop the Game - **4KtrE35pTuqwNc22QP58RT**
* Landed on Mars - **6SXRLE3kFht3wi0glxDueW**
* Where are Ü Now (with Justin Bieber) - **66hayvUbTotekKU3H4ta1f**

## Artists
### GET Artists
**/artists**<br>
This GET request will return an array of artists with their information (for sorting). The use case would be to generate enough artists to display on the table for at *least* one page.

## Albums

## Tracks