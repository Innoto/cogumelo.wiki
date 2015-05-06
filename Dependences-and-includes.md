### <a name="cogumelo_libs"/> Including Cogumelo libs

When you're working in a project, you have multiple library sources. First, you need to use your own libraries (the libraries of your app), also, you need to use the framework core libs and obviously, you might want to use vendor sources too. All files write into your app, have to be int .inc extension

**Including app classes:** for example, including the file "application/c_app/classes/controller/placesController.inc"
```
Cogumelo::load('controllers/placesController');
```
**Including core classes:** for example, including the file "core/c_classes/c_controller/DataController.inc"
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


## INSTALL VENDOR DEPENDENCES

Run from the root of the app './cogumelo installDependences' this command look Cogumelo all dependencies and install the app and within httpdocs client dependencies 'httpdocs/vendorServer' and client 'httpdocs/vendor'.

To add to our application modules (c_app/modules/nameModule/nameModule.php) dependencies or application in general (c_app/Cogumelo.php). In any of these sites are defined two arrays $dependences and $includesCommon. Within dependences we include dependencies:

```
public $dependences = array(
	// BOWER
	array(
	 "id" => "jquery",
	 "params" => array("jquery#1.*"),
	 "installer" => "bower",
	 "includes" => array("dist/jquery.js")
	),
	array(
	 "id" =>"jquery-ui",
	 "params" => array("jquery-ui"),
	 "installer" => "bower",
	 "includes" => array("jquery-ui.js", "themes/smoothness/jquery-ui.css")
	),
	array(
	 "id" =>"less",
	 "params" => array("less"),
	 "installer" => "bower",
	 "includes" => array("dist/less-1.7.5.min.js")
	),
	array(
	 "id" => "bootstrap",
	 "params" => array("bootstrap"),
	 "installer" => "bower",
	 "includes" => array()
	),
	// COMPOSER
	array(
	 "id" => "kint",
	 "params" => array("raveren/kint","1.0.*@dev"),
	 "installer" => "composer",
	 "includes" => array("Kint.class.php")
	),
	array(
	 "id" => "sqlFormatter",
	 "params" => array("jdorn/sql-formatter", "1.3.*@dev"),
	 "installer" => "composer",
	 "includes" => array("lib/SqlFormatter.php"),
         "autoinclude" => false
	)
);

```
Each dependence has its attributes:

* "id": in the case of client dependencies that is installed by Bower use the 'id' to give a name to the folder where the files are downloaded. For composer is ignored as composer creates a folder with the user name and into the name of another library.

* "params": indicate both bower as composer for the installation parameters in the case of 'Bower' in the array of params is only necessary to put a STRING with the parameters of the discharge. In the case of 'Composer' is necessary to put in a String array with "vendor/package" and another with the version.

* "installer": Indicate if the installer is bower, composer or manual.

* "includes": (Opcional) We indicate the URLs of the files to include the dependencies installed. Si no se indica este parámetro, no se realizará una carga automática de ningún fichero cuando se realice un "autoload"

* "autoinclude": (Opcional) Permite indicar si queremos o no que "autoload" cargue lo que indicamos en "includes"
