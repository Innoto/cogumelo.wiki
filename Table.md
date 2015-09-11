Table módule provides a table utility, ideal for admin side purposes. It allows acces to the Data controller and manage the data of your application. 

Have several very easy to implement functionalities:
 * Break down data into different sections acording a col value
 * Sort by col values
 * Transform data of rows acording regular expressions
 * Search 
 * Advanced filtering
 * Set command to execute over fields and relate it with any controller method
 * Export to .xls, csv and other formats.

## Creating a table 
To create table from cogumelo View you must declare two difefernt url and respective methos. One for display html and the other for provide table controller for data and actions.

### In first place 
* Set two urls and respective methods in your app/module
* Autoinclude table module in view with table::autoIncludes(). This will include all styles, js and other php scripts.

### table Methods  

 * static table::getTableHtml('tableId', '/tabledataurl')

### TableController Methods 
 * **__construct( $dataController ):** parameter is a data controller.
 * **setTabs($voFilterId, $tabsArray, $defaultTab):** when you use '*' as key, element with any col value will apear in this tab.
 * **setDefaultFilters(array $internalFilters):** Set default query filters values. Filter values that never change in table execution.
 * **setAffectsDependences( array $models ):** Model 'AffectsDependences' Parameter
 * **setJoinType( string $joinType):** in case of set AffectsDependences set join type, for example 'INNER'
 * **setSearchRefId($voFilterId):** Search id in VO filters array
 * **setActionMethod($visibleActionName, $actionId, $methodString):** Will add an action to table actions list. 3rd parameter must be a controller method, por example, the string 'deleteFromId($rowId)'. Available variables are $rowId (each row primary key value) and $primarikey (the id of primary key row in VO).
 * **setListMethodAlias($name):** list method in data Controller. default method is 'listItems'
 * **setCountMethodAlias($name):** count method in data Controller. default method is 'listCount'
 * **setEachRowUrl('"urlchain/".$rowId'):** Url for each row. Variable must be a php chain composition that includes the $rowId variable.
 * **setNewItemUrl($url):** Url for new table ittem
 * **setCol($colId, $visibleColName):**
 * **colRule($colId, $regexp):**
 * **setExportController($id, $name, $controller):** Set controller name to export data
 * **exec():** Finish table execution and return data

### All in short example
To define tabs, search and filters, you have to define each in one key into the modelVO::filters attribute like this
```
  var $filters = array(
    'tableSearch' => "name  LIKE CONCAT('%',?,'%') OR surname  LIKE CONCAT('%',?,'%')",
    'status' => "status = ?"
  );
```
The ids will be used in the table declaration to reference and connect find, tabs and filtering values.

####

> both methods are necesary in table view

#### Table html def 
```
  function tablePage(){

    // autoinclude table module
    table::autoIncludes();

    $this->template->setTpl('mypageForTable.tpl');
    
    // Call for table html passing an identificator and table Url data
    $tableHtml = table::getTableHtml('tableId', '/tableurldata');

    $this->template->assign('variableToSetTable',  $tableHtml);
    $this->template->exec();
  }

```

#### Table data def ####
```
  function tableData() {
    // autoinclude table module
    table::autoIncludes();

    // Include and instance your data controller
    Cogumelo::load('controller/LostController.php');
    $lostControl =  new LostController();

    // instance table controller and pass dataController
    $tabla = new TableController( $lostControl );

    // Setting tabs
    $tabla->setTabs('status', array('1'=>'Enabled', '2'=>'Disabled', '*'=> 'All elements' ), '*');


    // set id search reference.
    $tabla->setSearchRefId('tableSearch');

    // set your List and Count method names in controller
    $tabla->setListMethodAlias('listItems');
    $tabla->setCountMethodAlias('listCount');    

    // set table Actions
    $tabla->setActionMethod('Delete', 'delete', 'deleteFromId($rowId)');
    $tabla->setActionMethod('Move to enabled', 'enable', 'updateFromArray( array($primaryKey=>$rowId,  "status"=>1) )');
    $tabla->setActionMethod('Move to disabled', 'disable', 'updateFromArray( array($primaryKey=>$rowId,  "status"=>2) )');

    // set Urls
    $tabla->setEachRowUrl('"/tablaformulario/".$rowId');
    $tabla->setNewItemUrl('/tablanuevo/');

    // Set table columns
    $tabla->setCol('surname', 'Surname');
    $tabla->setCol('name', 'Name');
    $tabla->setCol('mail', 'E-Mail');
    $tabla->setCol('status', 'Status');
    $tabla->setCol('phone', 'Phone');

    // Set data transformation rulees (display numeric status col into string according with each values)
    $tabla->colRule('status', '#1#', 'Enabled');
    $tabla->colRule('status', '#2#', 'Disabled');

    // exec table
    $tabla->exec();
  }

```