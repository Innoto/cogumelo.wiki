### Index
- [Value objects(VO)](#wiki-value_objects)
- [Generating db tables on devel](#wiki-db_tables_devel)
- [Data controllers](#wiki-data_controllers)
- [Data Access Object(DAO)](#wiki-dao)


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
