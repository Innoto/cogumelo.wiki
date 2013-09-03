### Index
+ [Views](#wiki-views)
  - [Creating view](#wiki-creating_view)
  - [Auth en view](#wiki-auth_view)
  - [Parametros adicionales desde url](#wiki-param_view)

+ [Templates](#wiki-templates)


Views are defined as classes, that allows to the developer manage an simple interface beetwen http asks and controllers. For example, a simple "hello world", json response or acces to Template (smarty).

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

