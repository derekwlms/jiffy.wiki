## Approach

Jiffy is an AngularJS single-page app with Bootstrap CSS and ui-bootstrap.  It uses the [JavaScript File API](https://www.w3.org/TR/file-upload/) for all local file operations.

## NgDocs

See the [Ngdocs](http://paymenthorizons.com/jiffyfiles/docs).

Use `grunt docs` to update the ngdocs.  Then, run `node docserver.js` and [open in a browser](http://localhost:3000/docs).

## License
Jiffy is released under the [ISC License](https://opensource.org/licenses/ISC).  See LICENSE.txt.

## Contributing

The usual: fork, work your magic, send me a pull request.  

To share a file format definition, add it to a new folder under *file-definitions* and include the name (commented out) in *definition-names.txt*. 