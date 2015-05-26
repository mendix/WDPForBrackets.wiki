# MendixCodeManager.js

```JavaScript
        CommandManager                  = brackets.getModule('command/CommandManager'),
        DocumentManager                 = brackets.getModule('document/DocumentManager'),
        KeyEvent                        = brackets.getModule("utils/KeyEvent"),
        EditorManager                   = brackets.getModule('editor/EditorManager'),
```

```JavaScript
        SnippetsManager                 = require("lib/MendixSnippets"),

        MendixWorkshopManager           = require('lib/MendixWorkshopManager'),

        MendixWorkspaceManager          = require('lib/MendixWorkspaceManager');
```

```JavaScript
/*jslint vars: true, plusplus: true, devel: true, nomen: true, regexp: true, indent: 4, maxerr: 50 */
/*global define, $, brackets, DOMParser, ActiveXObject, console, window */

define(function (require, exports, module) {
    'use strict';

    var MODULE_NAME_CODER               = 'mendix.wdpforbrackets.coder',

        // External managers.
        CommandManager                  = brackets.getModule('command/CommandManager'),
        DocumentManager                 = brackets.getModule('document/DocumentManager'),
        KeyEvent                        = brackets.getModule("utils/KeyEvent"),
        EditorManager                   = brackets.getModule('editor/EditorManager'),

        SnippetsManager                 = require("lib/MendixSnippets"),

        MendixWorkshopManager           = require('lib/MendixWorkshopManager'),

        MendixWorkspaceManager          = require('lib/MendixWorkspaceManager');


    var MendixCodeManager = {
    ...
    }

});
```