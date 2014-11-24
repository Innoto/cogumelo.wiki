- [App](#wiki-app)
- [Module](#wiki-module)
 - [Using Module](#wiki-using-module)


## App
### app definition
```
class Cogumelo extends CogumeloClass
{

  public $dependences = array();
  public $includesCommon = array();
  function __construct() {
    parent::__construct();

    /*probandoMailing*/
    $this->addUrlPatterns( '#^page1$#', 'view:OtherView::viewmethod');

    /*MasterView*/
    $this->addUrlPatterns( '#^404$#', 'view:MasterView::page404' );
    $this->addUrlPatterns( '#^$#', 'view:MasterView::master' ); // App home url
  }
}

```
## Module
Modules are defined into:
 * **Framework core:** cogumelo/c_modules/
 * **Your application:** yourapp/c_app/modules/

Main rule about cogumelo modules is the priority including files, for example:
 * cogumelo/c_modules/**anymodule/anyfolder/hello.php**
 * yourapp/c_app/modules/**anymodule/anyfolder/hello.php**

When have 2 identical relative paths, **second path, allways will have priority over the first.**

### module definition
> All modules allways extends from Module abstract object, for example this **user.php** file

```
class user extends Module
{
  public $name = "user";
  public $version = "1.0";
  public $dependences = array(

  );

  public $includesCommon = array(
    'controller/UserController.php',
    'controller/UserAccessController.php',
    'model/UserVO.php',
    'model/RoleVO.php'
  );

  function __construct() {
    $this->addUrlPatterns( '#^'.MOD_USER_URL_DIR.'/loginform$#', 'view:UserView::loginForm' );
    $this->addUrlPatterns( '#^'.MOD_USER_URL_DIR.'/sendloginform$#', 'view:UserView::sendLoginForm' );
    $this->addUrlPatterns( '#^'.MOD_USER_URL_DIR.'/registerform$#', 'view:UserView::registerForm' );
    $this->addUrlPatterns( '#^'.MOD_USER_URL_DIR.'/sendregisterform$#', 'view:UserView::sendRegisterForm' );
  }

  // actions to do when execute initModules option of cogumelo script
  static function moduleRc() {
  }

}
```
### Using module
To use a module **from app or core**, you have to include it into setup $C_ENABLED_MODULES array. This will include the **modulename/modulename.php** file.
If you want to define urls in this module, you have to add it too into C_INDEX_MODULES 
