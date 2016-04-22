### Overview
The cogumelo modules are the way to add new customizable features for your own app. Modules are folders that can content a collection of urls, classes, data models, templates and all kind of client-side files (js,css,img..). We could define it to as an little app that you can use into your own app


### Defining a module

Define a class, and then set module name and version.
```
<?php


Cogumelo::load("coreController/Module.php");


class geozzyUser extends Module
{
  public $name = "geozzyUser";
  public $version = 1.0;

```

Set module autoincludes 
```
  public $includesCommon = array(
    'js/router/UserRouter.js',
    'js/model/UserSessionModel.js',
    'js/view/Templates.js'
  );
```

If you want to include the autoincludes in all framework executions without doing modulename::autoIncludes()
```
public $autoIncludeAlways = true;
```


### Enabling and using modules
The modules are istalled in two places. It could be into the framework _cogumelo/c_modules/_, or into your own app _application/c_app/modules_.

In both cases, if we want include a module in our app, we have to define it on cogumelo setup file.

`
$C_ENABLED_MODULES = array('i18n', 'mediaserver', 'devel', 'testmodule');
`

Modules will be loaded in the same array order.

### Modify or extend framework modules from your app
The framework modules could be very usefull, but sometimes we only need a part of that, or the code isn't exactly that we need.
From our app we can overwrite an existing file of the framework, replicating the same structure into the app modules.

For example, we have the file _c_modules/testmodule/testmodule.inc_, where are defined an group of urls and we want to rename to other url list. If we copy the file into our apps, on _c_app/modules/testmodule/testmodule.inc_ and modify it, we can use all the the module except this file. The framework will use allways first the app file if have the same name.