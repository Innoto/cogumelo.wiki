### Overview
The cogumelo modules are the way to add new customizable features for your own app. Modules are folders that can content a collection of urls, classes, data models, templates and all kind of client-side files (js,css,img..). We could define it to as an little app that you can use into your own app

### Enabling and using modules
The modules are istalled in two places. It could be into the framework _cogumelo/c_modules/_, or into your own app _application/modules_.

In both cases, if we want include a module in our app, we have to define it on cogumelo setup file.
`
$C_ENABLED_MODULES = array('i18n', 'mediaserver', 'devel', 'testmodule');
`

Modules will be loaded in the same array order.