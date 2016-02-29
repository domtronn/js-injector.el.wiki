# Third Parties - TBC

I have tried to design this package to integrate with third party libraries based on user preference. This page will help you understand _how_ `js-injector` integrates with third parties so you can set it up your own way.

### Modes

There are two modes of usage for `js-injector`

#### RequireJS Importing

Traditional [RequireJS](http://requirejs.org/) style importing within files that look like

```javascript
require('modulename', ['module1','module2'], function (Module1, Module2) { ... });
```

This version of require can be [configured](http://requirejs.org/docs/api.html#config) to use keywords for paths instead of relative paths to files. In order to import things correctly for projects that use this mechanism we need to know what the _*RequireJS Config*_ looks like.

##### The Require JS function 
> _e.g._ `get-require-js-config-function`

This function needs to return an [alist](http://www.gnu.org/software/emacs/manual/html_node/elisp/Association-Lists.html) between 

##### The File Alist function
> _e.g._ `get-files-alist-function`

##### Configuring `js-injector` to use the Third Party

Once you have the above to functions (`get-files-alist-function` & `get-require-js-config-function), you can set `js-injector` to use it by setting `js-injector-get-requirejs-func` to a property list containing the function (`:files`) to get the file alist and the function (`:config`) to get the require js config.
```elisp
(setq js-injector-get-requirejs-func 
      '(:files   get-files-alist-function
        :config  get-require-js-config-function))
```

#### Node Style CommonJS Importing

More commonly in Node apps, you use CommonJS' synchronous `require` definition which looks something like
```javascript
var x = require('module');
```

