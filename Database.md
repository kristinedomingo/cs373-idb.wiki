# Database

## Initializing
Flask-SqlAlchemy is use. The database name used in mySQL is mydb . In order to implement the data it had to be scraped from the Spotify API and modify it in order to give us the proper data. The 'scrappy` function from the scraper.py is called in order to gather the data. From there the functions 'get_artist_scrape, get_album_scrape, get_album_scrape' to get the specific json from the Spotify API. From there initializing the data functions 'create_albums, create_tracks, create_artist' that takes in the specific json which are Album, Tracks or Artist.