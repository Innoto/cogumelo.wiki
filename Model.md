### Index
- [Value objects(VO)](#wiki-value_objects)
- [Generating db tables on devel](#wiki-db_tables_devel)
- [Data controllers](#wiki-data_controllers)
- [Data Access Object(DAO)](#wiki-dao)
- [How to use data](#wiki-how-to-use)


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
### <a name="how-to-use"/> How to use data
The way to use use this model, is from the [data controllers](wiki/controller#wiki-data_controllers) 


