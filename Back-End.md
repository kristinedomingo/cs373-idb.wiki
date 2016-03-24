## Flask
[Flask](http://flask.pocoo.org/) is a Python web framework. It's primary usage was to, of course, run
the application, and to create a route `/` that sent the `index.html` file. 

It's most important usage was to create routes that the client-side framework, [AngularJS](https://angularjs.org/),
would use. For example, [idb.py](https://github.com/kristinedomingo/cs373-idb/blob/master/app/idb.py)
has an `@app.route('/get_artists')` that defined a function, `get_artist_data()`. This function
made a request to Spotify's Web API, parsed and amended the information, and returned the data in
a JSON format.

Then, on the client side, an AngularJS service `getArtists` used `$http.get('/get_artists')` to retrieve
the JSON information. Calling the API in this manner made certain things like sorting the model tables
very simple and easy. 

## SQLAlchemy
Text