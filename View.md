### Index

+ [Creating view](#wiki-creating_view)
+ [Auth en view](#wiki-auth_view)
+ [ Aditional parameters from url](#wiki-param_view)
+ [Templates](#wiki-templates)


Views are defined as classes, that allows to the developer manage an simple interface beetwen http asks and controllers. For example, a simple "hello world", json response or acces to Template (smarty).

### <a name="creating_view"/> Creating view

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
    $this->template->setTpl("cousadmin.tpl", "testmodule");
    $this->template->addClientScript('lib/cogumelo.table.js', 'client');
    $this->template->addClientStyles('css/cogumelo.table.css', 'client');
    $this->template->exec();   
  }
}
```
After, we can define calls any methods of this view from url def on **application/c_app/Cogumelo.inc**, setUrlPatterns() method
```

public function __construct() {
    $this->addUrlPatterns( '#^admin/resource/list$#', 'view:AdminViewResource::listResources' );
    $this->addUrlPatterns( '#^admin/resource/table$#', 'view:AdminViewResource::listResourcesTable' );
}
```

### <a name="auth_view"/> Access check in view

All view classes must have an accessCheck() method that determines if the asked method is accesible. This method returns ```true``` (if we allow access) or ```false``` (if access is denied).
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

### <a name="param_view"/> Aditional parameters from url

You can capture aditional parameters from url like this example into a OlaView? lass:
```
   function metodo($url_path=''){
     echo $url_path;
   }
```
In Cogumelo.inc file
```

  public function __construct() {
    parent::__construct();
    $this->addUrlPatterns( '#^metodo(.*)$#', 'view:Olaview::metodo' );
  }
```
### <a name="template_class"/> Template class methods 
from view, you can call to template object ```$this->template``` to use templates and assign css or js.
#### setTpl
Sets an tpl file. Second parameter is optional, references template from module.
```
$this->template->setTpl("cousadmin.tpl", "testmodule");
```
#### addClientScript
Add js to list. Second parameter is optional, used when reference js from module.
```
$this->template->addClientScript('js/cogumelo.table.js', 'client');
```
#### addClientStyles
Add css to list. Second parameter is optional, used when reference css from module.
```
$this->template->addClientStyles('styles/cogumelo.table.css', 'client');
```
#### exec
will compile and print template.
```
$this->template->exec(); 
```
#### execToString
will compile and return html string.
```
$pageHtml = $this->template->execToString(); 
```


#### Including css or js in template
Once you've asign the css and js, includes will be into variables ```{$css_includes}``` and ```{$js_includes}```


## <a name="templates"/> Templates

The abstract View class have an attribute that's an Template Object. This Template object encapsulates the vendor lib Smarty and can be used from our view class.

_Template folder are defined into application/setup.inc as TEMPLATE_DIR, ```application/templates``` as default_


