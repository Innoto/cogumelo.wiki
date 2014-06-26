### Index
- [Value objects(VO)](#wiki-value_objects)
- [Generating db tables on devel](#wiki-db_tables_devel)
- [Data controllers](#wiki-data_controllers)
- [Data Access Object(DAO)](#wiki-dao)
- [Result Object (DAOResult)](#wiki-daoresult)
- [How to use data](#wiki-how-to-use)
- [Configuring query cache with memcached](#wiki-cache)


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
Once you have this VO declared, you can enter into devel page to generate SQL tables on DataBase. [Learn how to activate devel module](#wiki-devel_module)

![sql devel](https://cloud.githubusercontent.com/assets/4938295/3401059/cdf3e1f6-fd4b-11e3-882b-0423edd23b98.png)

### <a name="dao"/> Data Access Object (DAO)

In this case, we explain how to work DAO with Mysql. The file is named UseradminMysqlDAO.inc into folder **application/c_app/classes/model/mysql/** Includes the most common methods already declared. You only need to declare filters and VO object.

- find
- listItems (returns an [DAOResult Object](#wiki-how-to-use))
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
Note: To understand how to work with filters, get a look into [Using data](wiki/controller#wiki-using_data) 

### <a name="daoresult"/> DAOResult Object

The DAOResult is the object that allows to controll the DB pointer from any sheet of the Framework, like controllers or views. After look-like ListItems() methods.

Provides the tipical methods to fetch or dump data after a query.
- fetch() move pointer to the next query result element and return VO
- fetchAll() return the complete result array of VO's
- count() how match elements have to list in the result (isn't the same of the data controll count() method)
- reset_fetch() resets the pointer again to the first element.
- fetchAll_RAW() the same of fetchAll(), but data cames raw instead into VO's

### <a name="how-to-use"/> How to use data
The way to use use this model, is from the [data controllers](controller#wiki-data_controllers) 

### <a name="cache"/> Configuring query cache with memcached
To use memcached on queries, you need to enable it at setup file. Memcached server and memcached php extension must be installed.
`define("DB_ALLOW_CACHE", true); `

Memcached options are defined on file conf/memcached.setup.php
```
// expiration time in seconds
define(MEMCACHED_EXPIRATION_TIME, 15);

global $MEMCACHED_HOST_ARRAY;
$MEMCACHED_HOST_ARRAY = array(
  array('host' => 'localhost', 'port' => 11211 )
);
```
