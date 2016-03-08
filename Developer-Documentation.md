## Approach

Jiffy is a JavaScript single-page app for flat file viewing and editing.  It uses the [JavaScript File API](https://www.w3.org/TR/file-upload/) for all local file operations.

Jiffy uses the following libraries:
* [AngularJS 1.x](https://angularjs.org/). I might port it to Angular 2 once that's ready.
* [Bootstrap CSS](http://getbootstrap.com/css/)
* [UI Bootstrap](https://angular-ui.github.io/bootstrap/), rather than Bootstrap JavaScript. Because it's the Angular way.
* [AngularUI Router](https://github.com/angular-ui/ui-router). But I may remove it later in the name of simplicity.
* [lodash](https://lodash.com/)

Jiffy deliberately does not use:
* [jQuery](https://jquery.com/). jqLite only, thank you. Because it's the Angular way.
* [RequireJS](http://requirejs.org/). Because I wanted to see if I could live without it. I did, quite happily.
* [Bulky](http://dev.sencha.com/extjs/5.1.0/examples/) [UI](http://demos.telerik.com/kendo-ui) [widget](http://demos.dojotoolkit.org/demos/) [libraries](http://webix.com/).  Jiffy sticks to standard HTML with AngularJS.

## Code Docs

See the [Ngdocs](http://paymenthorizons.com/jiffyfiles/docs).

Use `grunt docs` to update the ngdocs.  Then, run `node webserver.js` and [open in a browser](http://localhost/docs).

## License
Jiffy is released under the [ISC License](https://opensource.org/licenses/ISC).  See LICENSE.txt.

## Contributing

The usual: fork, work your magic, send me a pull request.  

To share a file format definition, add it to a new folder under *file-definitions* and include the name (commented out) in *definition-names.txt*. 