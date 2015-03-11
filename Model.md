### Index

### <a name="model_object"/> Model object 

Here is a simple Value Object example. File must be created into **application/c_app/classes/model/** with name **mymodelModel.php**
```
Cogumelo::load('coreModel/VO.php');
Cogumelo::load('coreModel/Model.php');



class  MymodelModel extends Model
{

  static $tableName = 'my_model';
  static $cols = array(
    // this is an Integer with primary key and auto increment
    'id' => array(
      'type' => 'INT',
      'primarykey' => true,
      'autoincrement' => true
    ),
    // a unique CHAR(30)
    'login' => array(
      'type' => 'CHAR',
      'size' => '30',
      'unique' => true
    ),
    // VARCHAR(200)
    'name'=> array(
      'type'=>'VARCHAR',
      'size' => '200'
    ),
    // Foreign key reference
    'photo' => array(
      'type'=>'FOREIGN',
      'vo' => 'ImageModel',
      'key' => 'id'
    )
  );

  // the filters
  var $filters = array(
      'find' => "UPPER(login)  LIKE CONCAT('%',UPPER(?),'%') OR UPPER(name) LIKE CONCAT('%', UPPER(?), '%')"
    );

  // the constructor (remember include two parameters or will fail relationships)
  function __construct( $datarray= array(), $otherRelObj = false ) {
    parent::__construct( $datarray, $otherRelObj );
  }
}
```
#### <a name="model_object_options"/> Model object column attributes
- 'primarykey'
- 'autoincrement' true sets autoincrement to the column
- 'size' in case of CHAR and VARCHAR
- 'unique' true sets unique this column
- 'type' attribute defines the type of column:
 * INT 
 * BIGINT
 * FLOAT
 * DATETIME
 * TIMESTAMP
 * BOOLEAN
 * CHAR
 * VARCHAR
 * TEXT
 * LONGTEXT
 * GEOMETRY  //SIG
    + POINT //SIG
    + LINESTRING //SIG
    + POLYGON //SIG
    + MULTIPOINT //SIG
    + MULTILINESTRING //SIG
    + MULTIPOLYGON //SIG
    + GEOMETRYCOLLECTION //SIG
 * FOREIGN (We have to define too the other Model and foreign key )
    + 'vo' attribute have to be assigned  the name of data Model
    + 'key' key of the model


### <a name="db_tables_devel"/> View and auto-generate db tables

Once you have this VO declared, you can enter into devel page to preview SQL tables on DataBase. [Learn how to activate devel module](#wiki-devel_module)

Create your database and tables using the [Cogumelo shell script](#cogumelo-shell-script)

![Model devel](https://cloud.githubusercontent.com/assets/4938295/6524142/d5dd5b46-c3f6-11e4-8801-ab9901532a99.png)

### <a name="dao"/> Data Access Object (DAO)

In this case, we explain how to work DAO with Mysql. The file is named UseradminMysqlDAO.inc into folder **application/c_app/classes/model/mysql/** Includes the most common methods already declared. You only need to declare filters and VO object.

- find
- listItems (returns an [DAOResult Object](#-daoresult-object))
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
- resetFetch() resets the pointer again to the first element.
- fetchAllRAW() the same of fetchAll(), but data cames raw instead into VO's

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
