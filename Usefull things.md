### Index
- [About devel module](#about-devel-module)
- [Log, error and debuging methods](#logs-errors-and-debugging)
 - [Advanced object debuging] (#advanced-object-debuging)


### <a name="devel_module"/> About Devel module
Default url for the dev module is http://site/dev

Devel must be inside enabled_modules array, into setup file.

`$C_ENABLED_MODULES = array('i18nGetLang', 'mediaserver', 'devel', '...');`

It's only accesible for allowed hosts, and access password must be defined too like this
```
$DEVEL_ALLOWED_HOSTS = array('127.0.0.1','10.77.1.200', '55.7.8.7');
define("DEVEL_PASSWORD", 'develpassword');
```

## <a name="log_errors_debug"/> Logs, errors and debugging

Log dir are defined into ```conf/setup.inc``` in LOGDIR constant. The static log() method on Cogumelo object is used to write logs. This method have two parameters but only one is required.

Calling method like this, you will write on ```cogumelo.log``` file by default
```
Cogumelo::log("Hello log");
```
With the optional second parameter, detail the name of log file, for example ```namelog.log```
```
Cogumelo::log("HEllo namelog file", "namelog");
```
**If you want to notice errors**, you have to use error method, that log the error into ```cogumelo_error.log``` and prints in the screen that ( Only if configuration ERRORS is true)
```
Cogumelo::error("I have a f**k*ng problem");
```
**Debug method*** will log into ```cogumelo_debug.log``` only if DEBUG is true, This is a good place to put debug information less relevant information, but useful when you have problems.
```
Cogumelo::debug("This is a less relevant but usefull information message");
```

### Advanced object debuging
With the Cogumelo::objDebug method, you can debug methods in real time using the devel module. Configuration ```DEBUG``` constant must be ```true```. You can see de objDebug dump into devel module.
```
Cogumelo::objDebug($object, "comments");
```
