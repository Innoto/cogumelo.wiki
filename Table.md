Table módule provides a table utility, ideal for admin side purposes. It allows acces to the Data controller and manage the data of your application. 

Have several very easy to implement functionalities:
 * Break down data into different sections acording a col value
 * Sort by col values
 * Transform data of rows acording regular expressions
 * Search 
 * Advanced filtering
 * Set command to execute over fields and relate it with any controller method
 * Export to .xls, csv and other formats.

## Creating a table ##
To create table from cogumelo View you must declare two difefernt url and respective methos. One for display html and the other for provide table controller for data and actions.

### In first place ###
* Set two urls and respective methods in your app/module
* Autoinclude table module in view with table::autoIncludes(). This will include all styles, js and other php scripts.

### Generating table html ###


### Table control provider ###

...

### All in short example

```
Cogumelo::load('c_view/View.php');
common::autoIncludes();

class Tview extends View
{

  function __construct($base_dir){
    parent::__construct($base_dir);
  }

  /**
  * Evaluate the access conditions and report if can continue
  * @return bool : true -> Access allowed
  */
  function accessCheck() {
    return true;
  }

  function main(){

    // autoinclude table module
    table::autoIncludes();

    $this->template->setTpl('mypageForTable.tpl');
    
    // Call for table html passing an identificator and table Url data
    $tableHtml = table::getTableHtml('tableId', '/tableurldata');

    $this->template->assign('variableToSetTable',  $tableHtml);
    $this->template->exec();
  }

  function tableData() {
    // autoinclude table module
    table::autoIncludes();

    // Include and instance your data controller
    Cogumelo::load('controller/LostController.php');
    $lostControl =  new LostController();

    // instance table controller and pass controller object and POST data
    $tabla = new TableController( $lostControl, $_POST );

    // Setting tabs
    $tabla->setTabs('status', array('1'=>'Enabled', '2'=>'Disabled', '*'=> 'All elements' ), '*');


    // set id search reference.
    $tabla->setSearchRefId('tableSearch');

    // set table Actions
    $tabla->setActionMethod('Delete', 'delete', 'deleteFromId($rowId)');
    $tabla->setActionMethod('Move to enabled', 'enable', 'updateFromArray( array($primaryKey=>$rowId,  "status"=>1) )');
    $tabla->setActionMethod('Move to disabled', 'disable', 'updateFromArray( array($primaryKey=>$rowId,  "status"=>2) )');
    

    // Set table columns
    $tabla->setCol('surname', 'Surname');
    $tabla->setCol('name', 'Name');
    $tabla->setCol('mail', 'E-Mail');
    $tabla->setCol('status', 'Status');
    $tabla->setCol('phone', 'Phone');

    // Set data transformation rulees (display numeric status col into string according with each values)
    $tabla->colRule('status', '#1#', 'Enabled');
    $tabla->colRule('status', '#2#', 'Disabled');

    // prints table JSON
    $tabla->returnTableJson();
    


  }
}
```