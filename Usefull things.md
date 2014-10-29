### Index
- [About devel module](#wiki-devel_module)
- [Including Cogumelo libs](#wiki-cogumelo_libs)
- [Basic url definition](#wiki-url_definition)
- [Logs, errors and debugin](#wiki-log_errors_debug)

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

### Advanced real time object debuging
With the Cogumelo::objDebug method, you can debug methods in real time using the devel module. Configuration ```DEBUG``` constant must be ```true``` 
```
Cogumelo::objDebug($object, "comments");
```





### <a name="cogumelo_libs"/> Including Cogumelo libs

When you're working in a project, you have multiple library sources. First, you need to use your own libraries (the libraries of your app), also, you need to use the framework core libs and obviously, you might want to use vendor sources too. All files write into your app, have to be int .inc extension

**Including app classes:** for example, including the file "application/c_app/classes/controller/placesController.inc"
```
Cogumelo::load('controllers/placesController');
```
**Including core classes:** for example, including the file "core/c_classes/c_controller/DataController?.inc"
```
Cogumelo::load('c_controller/DataController');
```
_As you can se, the diference beetwen this case and previous is the the "c" prefix_

**Including core vendor libs:** All vendor libs that are included in cogumelo core are installed in the folder c_vendor. This is an example to include smarty lib "core/c_vendor/Smarty/libs/Smarty.class.php"
```
Cogumelo::load('c_vendor/Smarty/libs/Smarty.class.php');
```
_Remember: when you use an vendor library you always might write file extension_

**Including app vendor libs:** All vendor libs from app are installed in the folder vendor. "appication/c_app/vendor/acmelib/acme.php"
```
Cogumelo::load('vendor/acmelib/acme.php');
```

### <a name="url_definition"/> Basic url definition

Into **aplication/c_app/Cogumelo.inc** we can define all url patterns on **setUrlPatterns()** method. You can define pattern as a regular expression and the direction like in the example, referencing the name of view and the view mettod like below. More info about [views](#wiki-views)
```
class Cogumelo extends CogumeloClass
{       
        
        function __construct()
        {
                parent::__construct();
        }
        
        protected function setUrlPatterns(){
                return  array(
                        // admin access & redirect
                        '#^admin(.*)$#' => 'view:Adminview::metodo',
                        '#^dev$#' => 'view:DevView::main',

                        '#^gobanksy$#' => 'redirect:http://banksy.co.uk',

                        // default views
                        '#^$#' => 'view:Adminview::metodo' // App home url
                );
        }
}       
```
_Options allowed are view: (Calls view class and execute a method) or redirect: (that makes an HTTP/1.1 301 redirect). Exist other advanced option called 'noendview' that is only used in module development_

### <a name="modules"/> Modules
In first place, you might see [folder structures](overview#folder-structures), where modules folder are in the app or in cogumelo.

``` ... ```
