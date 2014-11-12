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

'''
<?php
Cogumelo::load('c_view/View.php');
common::autoIncludes();

class Tview extends View
{

  function __construct($base_dir){
    parent::__construct($base_dir);
  }

  /**
  * Evaluar las condiciones de acceso y reportar si se puede continuar
  * @return bool : true -> Access allowed
  */
  function accessCheck() {
    return true;
  }

  function main(){
    /*$this->template->addClientStyles('styles/table.less');
    $this->template->addClientScript('js/table.js');*/
    table::autoIncludes();
    $this->template->setTpl('paxinaTabla.tpl');
    $this->template->assign('codigoTabla', table::getTableHtml('tview', '/tableinterfacedata') );
    $this->template->exec();
  }

  function tableData() {

    table::autoIncludes();


    Cogumelo::load('controller/LostController.php');
    $lostControl =  new LostController();

    // creamos obxecto taboa pasandolle o POST
    $tabla = new TableController( $lostControl, $_POST );

    // establecemos pestañas, así como o key identificativo á hora de filtrar
    $tabla->setTabs('lostProvince', array('1'=>'A Coruña', '2'=>'Lugo', '*'=> 'Toda Galicia' ), '*');


    // set id search reference.
    $tabla->setSearchRefId('tableSearch');

    // set table Actions
    $tabla->setActionMethod('Borrar', 'delete', 'deleteFromId($rowId)');
    $tabla->setActionMethod('Mover a Lla Coruña', 'moveToAcoruna', 'updateFromArray( array($primaryKey=>$rowId,  "lostProvince"=>1) )');
    $tabla->setActionMethod('Mover a Lugo', 'moveToLugo', 'updateFromArray( array($primaryKey=>$rowId,  "lostProvince"=>2) )');

    

    // Nome das columnas
    //$tabla->setCol('id', 'Id');
    $tabla->setCol('lostSurname', 'Apelido');
    $tabla->setCol('lostName', 'Nome');
    $tabla->setCol('lostMail', 'Correo');
    $tabla->setCol('lostProvince', 'Provincia');
    $tabla->setCol('lostPhone', 'Teléfono');

    // establecer reglas a campo concreto con expresions regulares
    $tabla->colRule('lostProvince', '#1#', 'A Coruña');
    $tabla->colRule('lostProvince', '#2#', 'Lugo');

    // imprimimos o JSON da taboa
    $tabla->returnTableJson();
    


  } // function loadForm()
}

'''