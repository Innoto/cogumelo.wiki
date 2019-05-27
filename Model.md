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
      'size' => '200',
      'default' => 'Default Name'
    ),
    // Foreign key reference
    'photo' => array(
      'type'=>'FOREIGN',
      'vo' => 'ImageModel',
      'key' => 'id'
    )
  );

  // the filters
  static $extraFilters = array(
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
- 'index' true sets index to this column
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


### <a name="methods"/> Model methods
#### Value methods
##### Model::setter($key, $value, $lang = false)

##### Model::getter($key, $lang)

##### Model::setterDependence($key, $model)

##### Model::getterDependence($key, $modelName)

##### Model::getAllData(['raw'|'onlydata'])  Default is 'raw'

#### Data control methods

##### Model::listItems($parameters)

##### Model::listCount($parameters)

##### Model::save($parameters)

##### Model::delete($parameters)

##### Model::getCols( $realCols = false ) 
 * when $realCols is true, get real col names, including lang variants

##### Model::transactionStart()
##### Model::transactionCommit()
##### Model::transactionRollback()


#### <a name="parameters"/> The $parameters attribute
```
array(
        'filters' => false, // array()
        'range' => false, // array( From, limit)
        'order' => false, //array('idOrder'=>-1) "1 DESC or -1 ASC"
        'fields' => false, // array()
        'joinType' => 'LEFT',
        'affectsDependences' => false, // array('anyModel', 'anyOtherModel')
        'cache' => false // cache with memcached
)
```


### <a name="how-to-use"/> Custom query methods
You can overwrite the auto-generated SELECT strings of  your model
```
  function customSelectListItems( $strExtraSQL, $allParamsExtraSQL ) {
    return "SELECT * from my_model $strExtraSQL";
  }

  function customSelectListCount( $strExtraSQL, $allParamsExtraSQL ) {
    return "SELECT count(*) from my_model $strExtraSQL";
  }
```

### <a name="internationalization"/> Internationalization
When we have a key that have to be internationalizated, we can define it into model at this way
```
    'description'=> array(
      'type' => 'TEXT',
      'size' => '300',
      'multilang' => true
    ),
```
The model will create one key for each language defined in LANG_AVAILABLE (configuration). In this case (description_es, description_en and description_en).

When you use getter and setter, you can specify the lang variable. If you doesn't set this lang var, it asumes LANG_DEFAULT (conf) value.

NOTICE: You can't set a foreing key column as multilanguaje


### <a name="daoresult"/> DAOResult Object

The DAOResult is the object that returns the **Model::listItems()** method

Provides the tipical methods to fetch or dump data after a query.

* fetch() move pointer to the next query result element and return VO
* fetchAll() return the complete result array of VO's
* count() how match elements have to list in the result (isn't the same of the data controll count() method)
* resetFetch() resets the pointer again to the first element.
* fetchAllRAW() the same of fetchAll(), but data cames raw instead into VO's



### <a name="how-to-use"/> Custom query methods
You can overwrite the auto-generated SELECT strings of  your model
```
  function customSelectListItems( $extraArrayParam ) {
    return "SELECT * from my_model $extraArrayParam['strSQL']";
  }

  function customSelectListCount( $extraArrayParam ) {
    return "SELECT count(*) from my_model $extraArrayParam['strSQL']";
  }
```
This is an example of $extraArrayParam array
```
    $extraArrayParam = [
      'strSQL'=>  $whereArray['string'] . $orderSTR . $rangeSTR . $groupBySTR,
      'strWhere' =>  $whereArray['string'],
      'strOrderBy' => $orderSTR,
      'strRange' => $rangeSTR,
      'strGroupBy' => $groupBySTR,
      'allParams'=> [
        'filters' => $filters,
        'range' => $range,
        'order'=> $order,
        'fields' => $fields,
        'joinType' => $joinType,
        'resolveDependences' => $resolveDependences,
        'groupBy' => $groupBy
      ]
    ];
```

### <a name="how-to-use"/> How to use data
The way to use use this model, is from the [data controllers](controller#wiki-data_controllers) 

### <a name="geo"/> Geometric data utilities
To manipulate geometric when read and write model from our app:
#### Decode
```
  DBUtils::decodeGeometry( $geometric_value_from_DB )
```
#### Encode (for ex. POINT data)
```
  DBUtils::encodeGeometry(
          array(
            'type' => 'POINT',
            'data'=> array( $lat, $lon
        );
```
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

### <a name="model_deploy"/> Model Deploys
When a project is already running wigth real data and you have to do changes in server or other working machines, model deploy, is the feature that allows update the table of a model or a SQL view.
To understand it, remember that a model update must allways be related with a module version.

#### <a name="model_deploy_moduleversion"/> 1 - Set the new module version

```
class geozzy extends Module {

  public $name = 'geozzy';
  public $version = 1.5;
  ...
```
#### <a name="model_deploy_create"/> 2 - Set a model deploy code
In this example, we're referencing to version 1.5 of module named 'geozzy', 'geozzy#1.5'. If we execute deploy, this code will execute.
```
class GenericExplorerModel extends Model
{
  var $notCreateDBTable = true;
  var $deploySQL = array(
    array(
      'version' => 'geozzy#1.5',
      'sql'=> '
        ALTER TABLE table_name
        ALTER COLUMN column_name datatype
      '
    )
  );
```
The ['executeOnGenerateModelToo' => true] parameter will execute too when we make the createTables into generateModel action
```
class GenericExplorerModel extends Model
{
  var $notCreateDBTable = true;
  var $deploySQL = array(
    array(
      'version' => 'geozzy#1.5',
      'executeOnGenerateModelToo' => true,
      'sql'=> '
        DROP VIEW IF EXISTS geozzy_generic_explorer_index;
        CREATE VIEW geozzy_generic_explorer_index AS
         ...
      '
    )
  );
```
#### <a name="model_deploy_devel"/> 3 - Preview the deploy execution 
As the same way that in the createTables, you can check the code that will execute in a project deploy for all models entering in /devel url. 
#### <a name="model_deploy_execute"/> 4 - Execute the deploy
```
pblanco@verme:~/$ ./cogumelo deploy
Modules deploy SQL code executed
Modules registered

```
#### <a name="model_deploy_view"/> 5 - How check history of deploy executions
Deploys system will log all the model deploy SQL code into cogumelo_deploy.log file
