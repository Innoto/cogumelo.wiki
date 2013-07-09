### Value objects (VO)

Here is a simple Value Object example. File must be created into application/c_app/classes/model/ with name nameVO.inc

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
    );

    function __construct($datarray = array())
    {
      parent::__construct($datarray);
    }
}

```

**Generating db tables on devel**

Once you have this VO declared, you can enter into devel page to generate SQL tables on DataBase?. DEVEL PAGE CAPTURE

### Data Access Object (DAO)