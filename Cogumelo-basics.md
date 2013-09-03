### Index
- [Including Cogumelo libs](#wiki-cogumelo_libs)
- [Basic url definition](#wiki-url_definition)

+ [Views](#wiki-views)
  - [Creating view](#wiki-creating_view)
  - [Auth en view](#wiki-auth_view)
  - [Parametros adicionales desde url](#wiki-param_view)

+ [Templates](#wiki-templates)

+ [Controllers](#wiki-controllers)

+ [Data](#wiki-data)
  - [Value objects(VO)](#wiki-value_objects)
  - [Generating db tables on devel](#wiki-db_tables_devel)
  - [Data controllers](#wiki-data_controllers)
  - [Data Access Object(DAO)](#wiki-dao)

+ [Logs, errors and debugin](#wiki-log_errors_debug)

### <a name="devel_module"/> About devel module
Default url for the dev module is http://site/dev

Devel must be inside enabled_modules array, into setup file.

`$C_ENABLED_MODULES = array('i18nGetLang', 'mediaserver', 'devel', 'testmodule');`

It's only accesible for allowed hosts, and access password must be defined too like this
```
$DEVEL_ALLOWED_HOSTS = array('127.0.0.1','10.77.1.200', '55.7.8.7');
define("DEVEL_PASSWORD", 'develpassword');
```




### <a name="cogumelo_libs"/> Including Cogumelo libs

When you're working in a project, you have multiple library sources. First, you need to use your own libraries (the libraries of your app), also, you need to use the framework core libs and obviously, you might want to use vendor sources too. All files write into your app, have to be int .inc extension

**Including app classes:** for example, including the file "application/c_app/classes/controllers/data/placesController.inc"
```
Cogumelo::load('controllers/data/placesController');
```
**Including core classes:** for example, including the file "core/c_classes/c_controllers/data/DataController?.inc"
```
Cogumelo::load('c_controllers/data/DataController');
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

### <a name="views"/> Views

Views are defined as classes, that allows to the developer manage an simple interface beetwen http asks and controllers. For example, a webpage print or a json response.

#### <a name="creating_view"/> Creating view

To define a view, you must create a file that contains the class that heritages from core View Class. This file goes into **application/classes/view/**
```
Cogumelo::load('c_view/View');

class OlaView extends View
{
  function __construct(){
    parent::__construct();
  }

  function accessCheck() {
    return true;
  }

  function method1(){
              
  }

  function method2(){
              
  }
}
```
After, we can define calls any methods of this view from url def on **application/c_app/Cogumelo.inc**, setUrlPatterns() method
```
protected function setUrlPatterns(){
  return  array(
    // admin access & redirect
    '#^method1$#' => 'view:OlaView::method1',
    '#^method2$#' => 'view:OlaView::method2'
  );
}
```

#### <a name="auth_view"/> Access check in view

All view classes must have an accessCheck() method that determines if the asked method is accesible. This method returns true (if we allow access) or false (if access is denied).
```
function accessCheck() {

                if($_SERVER["REMOTE_ADDR"] != "127.0.0.1"){
                        Cogumelo::error("Must be developer machine to enter on this site");
                        return false;
                }
                else
                        return true;

        }
```

#### <a name="param_view"/> Aditional parameters from url

You can capture aditional parameters from url like this example into a OlaView? lass:
```
   function metodo($url_path=''){
     echo $url_path;
   }
```
In Cogumelo.inc file
```
   protected function setUrlPatterns(){
     return  array(
       '#^metodo(.*)$#' => 'view:Olaview::metodo',
     );
   }
```

### <a name="templates"/> Templates

The abstract View class have an attribute that's an Template Object. This Template object encapsulates the vendor lib Smarty and can be used from our view class.

_Template folder are defined into application/setup.inc as TEMPLATE_DIR, "application/templates" as default_

## <a name="controllers"/> Controllers

## <a name="data"/> Data

### <a name="value_objects"/> Value objects (VO)

Here is a simple Value Object example. File must be created into **application/c_app/classes/model/** with name **nameVO.inc**
```
Cogumelo::load('c_model/VO');

class UseradminVO extends VO
{       
        static $tableName = 'useradmin';
        static $cols = array(
                'id' => array(
                        'type'=>'INT', 
                        'primarykey'=>true,
                        'autoincrement'=>true
                ),
                'login' => array(
                        'name' => 'Alias', 
                        'type'=>'CHAR', 
                        'size'=>10
                ),
                'passwd'=> array(
                        'name' => 'Contraseña', 
                        'type'=>'CHAR',
                        'size' => '30'
                ),
                'name'=> array(
                        'name' => 'Nombre', 
                        'type'=>'CHAR', 
                        'size'=>50
                ),
                'time_lastlogin' => array(
                        'name' => 'Último acceso', 
                        'type'=>'DATETIME'
                )
        );

        function __construct($datarray = array())
        {
                parent::__construct($datarray);
        }
}
```

### <a name="db_tables_devel"/> Generating db tables on devel
Once you have this VO declared, you can enter into devel page to generate SQL tables on DataBase?. DEVEL PAGE CAPTURE

### <a name="dao"/> Data Access Object (DAO)

In this case, we explain how to work DAO with Mysql. The file is named UseradminMysqlDAO.inc into folder **application/c_app/classes/model/mysql/** Includes the most common methods already declared. You only need to declare filters and VO object.

- find
- listItems
- listCount
- create
- update
- delete

```
Cogumelo::load('c_model/mysql/MysqlDAO');
Cogumelo::load('model/UseradminVO');

class MysqlUseradminDAO extends MysqlDAO
{
        var $VO = "UseradminVO";
        var $filters = array(
                        'find' => "name  LIKE CONCAT('%',?,'%') OR login LIKE CONCAT('%', ?, '%')",
                        'edadmax' => "edad <= ?",
                        'edadmin' => "edad >= ?"
                );


}
```

### <a name="data_controllers"/> Data controllers

This class must inherit from Datacontroller class. All basic methods are created in this abstract class. Like the VO, have included a group of data common methods:

- find($id, $key=false)
- listItems($filter = array(), $range = array()
- listCount($filter = array())
- create($data) ($data can be an array or VO object)
- update($data) ($data can be an array or VO object)
- delete($id)

```
Cogumelo::load('c_controllers/data/DataController');
Cogumelo::load('model/UseradminVO');

class  UseradminController extends DataController
{
        var $data;

        //
        //      class constructor, creates useradmin Facade object
        //
        function __construct()
        {       
                $this->data = new Facade("Useradmin");
                $this->voClass = 'UseradminVO';
        }
}
```

## <a name="log_errors_debug"/> Logs, errors and debugging

Log dir are defined into **conf/setup.inc** in LOGDIR constant. The static log() method on Cogumelo object is used to write logs. This method have two parameters but only one is required.

Calling method like this, you will write on **cogumelo.log** file by default
```
Cogumelo::log("HEllo log");
```
With second parameter, we detail the name of log file, for example **namelog.log**
```
Cogumelo::log("HEllo namelog file", "namelog");
```
If you want to notice errors, you have to use error method, that log the error into **cogumelo_error.log** and prints in the screen that ( Only if configuration ERRORS is true)
```
Cogumelo::error("I have a f**k*ng problem");
```
Debug method will log into **cogumelo_debug.log** only if DEBUG is true, This is a good place to put debug information less relevant information, but useful when you have problems.
```
Cogumelo::debug("This is a less relevant but usefull information message");
```