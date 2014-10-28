## Index

- [Introduction](wiki/Environment-overview#wiki-introduction)
- [Folder structures](wiki/Environment-overview#wiki-folder_structures)
- [Framework Install](wiki/Environment-overview#framework-install)
 - [Basic Dependences index](wiki/Environment-overview#framework-dependences)
 - [Apache setup](wiki/Environment-overview#wiki-apache)
 - [Bower and Composer](wiki/Environment-overview#bower)

## <a name="introduction"/>Introduction

Cogumelo is another simple PHP Framework used by several web sites. Provides lots of easy-use (object oriented) libraries that make posible to create an automatic Model-View-Controller and manage related databases. (Database Systems that are compatible with php5 are easy to adapt to Data Access Object system, but at the moment only have Mysql support)

It's easily ampliable with modules and very configurable and adaptable to any web solution.

## <a name="folder_structures"/>Folder structures

**A typical dev enviroment**

In a dev enviroment, we use to copy the Cogumelo Core version that want to use, and at same folder level, all the projects that depends from this version. If we want, can install this cogumelo Core in eny place of OS. You could need it in production enviroments. 

![core](https://raw.github.com/pablinhob/cogumelo/master/doc_files/Env.jpeg)

**Framework Core Structure**

This the detailed folder structure of (Cogumelo_1.x) foldder of last graph. 

![core](https://raw.github.com/pablinhob/cogumelo/master/doc_files/core.jpeg)

**App Structure**

Here an app of the same fold.

![core](https://raw.github.com/pablinhob/cogumelo/master/doc_files/app.jpeg)

## <a name="framework-install"/>Framework Install

### <a name="dependences"/>Dependences index

+ We use to run it on the "LTS Ubuntu Server" dist
+ Mysql (MyIsam)
+ Apache2
  * mod-rewrite
+ PHP 5.3
  * php5-memcached
  * php5-mysqlnd (for mysql prepared statments)
+ Bower
+ mail server (we use Exim4)
+ Memcached

### <a name="apache"/>Apache setup

You must ensure that .htaccess are allowed and mod-rewrite enabled. Next we explain how to do this.

**Important: .htaccess files must be enabled**

Cogumelo's Request System needs to Override Apache's settings througth .htaccess files, so you must allow this on your Apache config file.

- Apache1.x: Go to /etc/apache/ and edit a file named "httpd.conf".
- Apache2: Go to /etc/apache2/sites-avaliable/ and edit a file named "default".

Set 'AllowOverride' to 'All' in your DocumentRoot block (there are two places where you must change 'None' to 'All').
```
<VirtualHost *:80>

  ServerName fokerproject 
  ServerAdmin webmaster@localhost
  DocumentRoot /Proxectos/fokerproject/httpdocs/

  <Directory />
    Options FollowSymLinks
    AllowOverride all 
  </Directory>

  <Directory /Proxectos/fokerproject/httpdocs/>
    Options Indexes FollowSymLinks MultiViews
    AllowOverride all 
    Order allow,deny
    allow from all
  </Directory>

  LogLevel warn
  ErrorLog ${APACHE_LOG_DIR}/error.log
  CustomLog ${APACHE_LOG_DIR}/access.log combined

</VirtualHost>
```
Remember: you must restart Apache after all conf changes
```
sudo service apache2 restart
```
Cogumelo's Request System also needs mod-rewrite enabled to work propertly. Check if this apache module is enabled.

- Apache2:
```
sudo a2enmod rewrite
```

**Basic installation**
```
...
```