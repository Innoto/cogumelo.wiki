# Install Vendor Dependences

We need to have installed on your system and git svn.

## INSTALL BOWER

We install nodejs and NPM installed but we have to continue with the installation of bower.
(Tested on UBUNTU 14.04)

`sudo apt-get install nodejs-legacy`

`sudo apt-get install npm`

(version npm = 1.3.10)(version nodejs = v0.10.25)

Install bower:
`sudo npm install -g bower`

If you have problems installing or running nodejs bower follow these additional steps:
(Tested on UBUNTU 12.04)

`sudo apt-get install python g++ make`

`sudo add-apt-repository ppa:chris-lea/node.js`

`sudo apt-get update`

`sudo apt-get install nodejs`

(version de npm = 1.4.28)(version de nodejs = v0.10.32)

We return run setup bower
`sudo npm install -g bower`


***

## INSTALL COMPOSER

Composer already installed in the project need not be installed. Anyway I leave the lines in installation

-Instalando composer
`curl -sS https://getcomposer.org/installer | php`

Or if you don't have curl:
`php -r "readfile('https://getcomposer.org/installer');" | php`


For any composer error when downloading a dependence cogumelo advise running "php composer.phar update" if madness at the root of the project or "composer update" if you have it installed on your system.

***

## INSTALL DEPENDENCES

Run from the root of the app './cogumelo installDependences' this command look Cogumelo all dependencies and install the app and within httpdocs client dependencies 'httpdocs / vendorServer' and client 'httpdocs / vendor'.

To add to our application modules (c_app/modules/nameModule/nameModule.php) dependencies or application in general (c_app/Cogumelo.php). In any of these sites are defined two arrays $dependences and $includesCommon. Within dependences we include dependencies:

`public $dependences = array(`
`// BOWER`

`array(`
 `"id" => "jquery",`

 `"params" => array("jquery#1.*"),`

 `"installer" => "bower",`

 `"includes" => array("dist/jquery.js")`

`),`

`array(`
 `"id" =>"jquery-ui",`

 `"params" => array("jquery-ui"),`

 `"installer" => "bower",`

 `"includes" => array("jquery-ui.js", "themes/smoothness/jquery-ui.css")`

`),`

`array(`
 `"id" =>"less",`

 `"params" => array("less"),`

 `"installer" => "bower",`

 `"includes" => array("dist/less-1.7.5.min.js")`

`),`

`array(`
 `"id" => "bootstrap",`

 `"params" => array("bootstrap"),`

 `"installer" => "bower",`

 `"includes" => array()`

`),`

`// COMPOSER`
`array(`
 `"id" => "kint",`

 `"params" => array("raveren/kint","1.0.*@dev"),`

 `"installer" => "composer",`

 `"includes" => array("Kint.class.php")`

`),`

`array(`
 `"id" => "sqlFormatter",`

 `"params" => array("jdorn/sql-formatter", "1.3.*@dev"),`

 `"installer" => "composer",`

 `"includes" => array("lib/SqlFormatter.php")`

`)`

`);`

Each dependence has its attributes:

* "id": in the case of client dependencies that is installed by Bower use the 'id' to give a name to the folder where the files are downloaded. For composer is ignored as composer creates a folder with the user name and into the name of another library.

* "params": indicate both bower as composer for the installation parameters in the case of 'Bower' in the array of params is only necessary to put a STRING with the parameters of the discharge. In the case of 'Composer' is necessary to put in a String array with "vendor/package" and another with the version.

* "installer": Indicate if the installer is bower or composer.

* "includes": We indicate the URLs of the files to include the dependencies installed.