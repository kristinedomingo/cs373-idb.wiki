# Database

## Initializing
Flask-SqlAlchemy is use. The database name used in mySQL is mydb . In order to implement the data it had to be scraped from the Spotify API and modify it in order to give us the proper data. The `scrappy` function from the scraper.py is called in order to gather the data. From there the functions `get_artist_scrape(), get_album_scrape(), get_album_scrape()` to get the specific json from the Spotify API. From there initializing the data functions `create_albums(), create_tracks(), create_artist()` that takes in the specific json which are Album, Tracks or Artist. From there each function adds a row to the table with there specific attributes. Lastly the scraper is set off with a default limit of 350 tracks. All the missing tracks have to be added via getting them from the albums_json.

## Relationships 
There is a one to many relationship in the database between tracks and Albums. In order to relate them a foreign album id was created. There are 2 many to many relationships. First one is artist and album in order to relate them. A table name artists had to be created after words it grabs the id from the artist