Php script to execute in console to provide utilities from cogumelo to the coder. 

The principal advantage of developing it in php is that we can load everything of the framework to work with it, and also allows to execute actions we used to do with Apache (as database operations, caché cleaning,...) without external attack danger.

Then we place the file where we want and give it execution permissions and we can run it with: _./cogumelo arg1 [arg2]_

The cogumelo modules needed are loaded at the beginning of the script with the _require_once_ call, and also we can define there the constants we will need.

To execute the commands we use mainly the _exec_ function.

Utilities available for ./cogumelo [arg] are the follow:

- [setPermission](#wiki-setPermission)
- [createDB](#wiki-createDB)
- [createTables](#wiki-createTables)
- [bckDB](#wiki-bckDB)
- [restoreDB arg](#wiki-restoreDB-arg)
- [installDependences](#wiki-installDependences)
- [rotateLogs](#wiki-rotateLogs)
- [flush](#wiki-flush)

***

### <a name="setPermission"/>setPermission        
   Create folders if needed (backups, logs, temporary files) and gives them user permissions  
   ```
   $ ./cogumelo setPermissions
   `Permissions ready!
   ```

### <a name="createDB"/>createDB
   Create database and user from the configuration file using DevelDBController from cogumelo. 
   It will ask for an user with permissions to execute it.
   ```
   $ ./cogumelo createDB
   Enter an user with privileges:
   root
   Enter the password:
   ******
   Datase created!
   ```
 
### <a name="createTables"/>createTables          
   Generate database tables using funcionalities from ModuleContoller and DevelDBController.
   ```
    $ ./cogumelo createTables
   Generated db tables
   ```

### <a name="bckDB"/>bckDB              
   It accepts one parameter to set the file name; if empty, builds it from data and DB name.
   Here we used _popen_ instead of _exec_ as we need to ask the password during shell execution to avoid security problems when dumping the database.
   ```
   $ ./cogumelo bckDB file
   Enter an user with privileges: root
   Enter password: 
   Your db was successfully saved!
   ```
   
### <a name="restoreDB-arg"/>restoreDB arg      
   It requires the dump file to restore.
   Here its used popen instead of exec as we need to ask the password during shell execution to avoid security problems when restoring the database.
   ```
   $ ./cogumelo restoreDB file.sql.gz
   Enter an user with privileges: root
   Enter password: 
   Your db was successfully restored!
   ```

### <a name="installDependences"/>installDependences  
   Search dependences in every module of Cogumelo and is the proyect and install then using Bower or Composer.  
   ```
   $ ./cogumelo installDependences
   ```


### <a name="rotateLogs"/>rotateLogs
   Rotate the logs, saving them compressed with the date.
   ```
   $ ./cogumelo rotateLogs
   The logs have been stored
   ```

### <a name="flush"/>flush               
   Restores the right permissions and remove all the files in the temporary folder
   ```
   $ ./cogumelo flush
   Temporary files deleted!
   ```

** This two last functions will be executed through a _wget_ call over a php file called cogumelo-script.php which is placed at root directory  as we need them to be executed by apache. In this new file we will check the conexion to ensure that it is from localhost and then we will do the action specified in the parameter passed.

For any function involving manipulating folders or files we must do it throught this because it will ensure us to have access to the files and also the right setting of permissions in everything.
