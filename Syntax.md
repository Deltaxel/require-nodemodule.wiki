## Supported syntaxes

### Sync syntax

Loading a node.js module:  
`var mod = require('module');`

Loading a file in a module:  
`var mod = require('module/file');`

Loading a file:

    var file = require('./file');
    var file = require('./file.js');
    var file = require('../file');

Loading a directory:

    var file = require('./dir/'); // same as require('./dir/index.js')  
    var file = require('../dir/'); // same as require('../dir/index.js')


### Configuration syntax
    require.config({
        baseUrl: 'js'
    });

`baseUrl` will set the default directory in which your js files are.