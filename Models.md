# UML
![](http://yuml.me/862929bf)

[UML](https://github.com/kristinedomingo/cs373-idb/blob/master/UML.pdf)

The data model uses three pillars of information:

1.  Artist
2.  Album
3.  Track

### Artist
properties:
*  name: It give a string of the name of the Artist
*  num_albums: Returns an Integer of the number of Albums that specific Artist has made 
*  recent_album: Returns a String of the current album that Artist has release
*  top_tracks: Return a String of the number one hit track the artist has.
*  popularity: Return an Integer of the awesomeness of the Artist based on Spotify ranking

### Album
Properties:
*  name: A string name of the Album
*  date: A date object of the date created by Album
*  length: An Integer of the length of the Album usually in milliseconds
*  num_tracks: An integer that shows the number of Tracks in the Album
*  artists: A String identifying who wrote the Album

### Track
Properties:
*  title: A String The name of the Track
*  artist_name: A String of the Artist who wrote the Track
*  release_date: A Date-object that give the Date of the creation of the Track
*  album: A String of the Album the Track is in.
*  duration: An Integer of how long the song is in milliseconds