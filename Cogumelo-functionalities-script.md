Php script to execute in console to provide utilities from cogumelo to the coder. It allows to execute things like database operations without external attack danger.

To make this kind of script, we need to put a header to indicate where it can be executed, and also -q to accept parameters: _#!/usr/bin/php_

Then we place the file where we want and give it execution permissions and we can run it with: _./cogumelo arg1 [arg2]_

The cogumelo modules needed are loaded at the beginning of the script with the _require_once_ call, and also we can define there the constants we will need.

To execute the commands we use mainly the _exec_ function.

Utilities available in this script:

 - **flush**                 to remove temporary files
   Restores the right permissions and remove all the files in the temporary folder

   ` $ ./cogumelo flush`

   `Temporary files deleted!`

 - **setPermission**         to set the folder permissions
   Create folders if needed (backups, logs, temporary files) and gives them user permissions  

 - **creteDB**               to create a database
   Create database and user from the configuration file using DevelDBController from cogumelo. 
   It will ask for an user with permissions to execute it.

   `$ ./cogumelo createDB`

   `Enter an user with privileges:`
   `root`

   `Enter the password:`
   `******`

   `Datase created!`
 
 - **creteTables**           to generate the tables
   Generate database tables using funcionalities from ModuleContoller and DevelDBController.

   `$ ./cogumelo createTables`

   `Generated db tables`

 - **bckDB**                 to do a DB backup (optional arg: filename)
   It accepts one parameter to set the file name; if empty, builds it from data and DB name.
   Here we used _popen_ instead of _exec_ as we need to ask the password during shell execution to avoid security problems when dumping the database.

   `$ ./cogumelo bckDB file`

   `Enter an user with privileges: root`

   `Enter password: `

   `Your db was successfully saved!`
   
 - **restoreDB arg**         to restore a database
   It requires the dump file to restore.
   Here its used popen instead of exec as we need to ask the password during shell execution to avoid security problems when restoring the database.

   `$ ./cogumelo restoreDB file.sql.gz`

   `Enter an user with privileges: root`

   `Enter password: `

   `Your db was successfully restored!`

 - **installDependences**    to install all modules dependencies

   `$ ./cogumelo installDependences`



