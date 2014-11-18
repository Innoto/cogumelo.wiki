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
### module definition
> All modules allways extends from Module abstract object.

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
}
```
### using modules (from app or core)

