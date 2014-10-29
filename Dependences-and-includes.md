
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