# MendixCodeManager.js

We first need to load some brackets managers that we need to create the functionality that the code manager needs to be able to do. 

```JavaScript
        CommandManager                  = brackets.getModule('command/CommandManager'),
        DocumentManager                 = brackets.getModule('document/DocumentManager'),
        KeyEvent                        = brackets.getModule("utils/KeyEvent"),
        EditorManager                   = brackets.getModule('editor/EditorManager'),
```

After that we load our own managers that provide certain functionalities.

```JavaScript
        SnippetsManager                 = require("lib/MendixSnippets"),

        MendixWorkshopManager           = require('lib/MendixWorkshopManager'),

        MendixWorkspaceManager          = require('lib/MendixWorkspaceManager');
```
