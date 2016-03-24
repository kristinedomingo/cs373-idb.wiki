## AngularJS

#### Routing
Text

#### Displaying Data Dynamically
AngularJS is used in almost every page of the website to display information dynamically. For example,
on the ["About"](http://sweetmusic.me/#/about) page of the website, there exists an a `<div>` with
the `ng-repeat` tag
that iterates over an array of JSON information in
[controller.js](https://github.com/kristinedomingo/cs373-idb/tree/master/app/static/js). A `<div>` is
created for each element in the array, which contains information about each team member.

This feature is used extensively in both the table pages and the details pages of the website. The
information displayed in those pages come from an API request made on the back-end. AngularJS takes
that information and inserts it into the code of the static HTML pages when they are loaded.


## Bootstrap
[Bootstrap](http://getbootstrap.com/) is an HTML, CSS, and Javascript framework that is used in
all HTML pages of this project. The [grid system](http://getbootstrap.com/css/#grid) is utilized
heavily in order to not only organize the pages, but also make the website mobile-responsive.

Other components of the framework were used as well, particularly the
[tables](http://getbootstrap.com/css/#tables) component, used to style the model table pages. 