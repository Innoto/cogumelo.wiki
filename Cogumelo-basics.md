## Index

- Install and run first app
- Using devel module
- Including Cogumelo libs
- Basic url definition

[Views](#wiki-views)
  - Creating view
  - Auth en view
  - Parametros adicionales desde url

[Templates](#wiki-templates)

[Controllers](#wiki-controllers)

[Data](#wiki-data)
  - Value objects (VO)
  - Generating db tables on devel
  - Data controllers
  - Data Access Object (DAO)

[Logs, errors and debugin](#wiki-log_errors_debug)

## Including Cogumelo libs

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

## Basic url definition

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

## <a name="views"/> Views

Views are defined as classes, that allows to the developer manage an simple interface beetwen http asks and controllers. For example, a webpage print or a json response.

### Creating view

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

### Access check in view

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