## Index

- [Introduction](#wiki-introduction)
- [Folder structures](#wiki-folder_structures)
- [Resolving framework dependences and Apache setup](#wiki-dependendes_server)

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

## <a name="dependendes"/>Resolving dependences

+ LAMP (Linux, Apache, Mysql and PHP5; we allways use Ubuntu LTS)
 - Mysql (mysam)
 - Apache2
  * mod-rewrite
 - PHP 5.3
  * php5-imagick
  * php5-memcached
  * php5-mysqlnd (for mysql prepared statments)
+ Exim4 mail server
+ Memcached

## <a name="apache"/>Resolving dependences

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
        DocumentRoot /home/pblanco/Desarrollo/0.4_Proxectos/fokerproject/httpdocs/

        <Directory /home/pblanco/Desarrollo/0.4_Proxectos/fokerproject/httpdocs/>
                Options FollowSymLinks
                AllowOverride all 
        </Directory>
        <Directory /home/pblanco/Desarrollo/0.4_Proxectos/fokerproject/httpdocs/>
                Options Indexes FollowSymLinks MultiViews
                AllowOverride all 
                Order allow,deny
                allow from all
        </Directory>

        ScriptAlias /cgi-bin/ /usr/lib/cgi-bin/
        <Directory "/usr/lib/cgi-bin">
                AllowOverride all 
                Options +ExecCGI -MultiViews +SymLinksIfOwnerMatch
                Order allow,deny
                Allow from all
        </Directory>

        ErrorLog ${APACHE_LOG_DIR}/error.log

        # Possible values include: debug, info, notice, warn, error, crit,
        # alert, emerg.
        LogLevel warn

        CustomLog ${APACHE_LOG_DIR}/access.log combined

    Alias /doc/ "/usr/share/doc/"
    <Directory "/usr/share/doc/">
        Options Indexes MultiViews FollowSymLinks
        AllowOverride None
        Order deny,allow
        Deny from all
        Allow from 127.0.0.0/255.0.0.0 ::1/128
    </Directory>

</VirtualHost>
```
Remember: you must restart Apache after all conf changes
```
sudo apache2ctl restart
```
Cogumelo's Request System also needs mod-rewrite enabled to work propertly. Check if this apache module is enabled.

- Apache2: Go to /etc/apache2/mods-enabled/ and check if a link named "rewrite.load" exists. If not create it pointing to /etc/apache2/mods-avaliable/rewrite.load
```
sudo ln -s /etc/mods-available/rewrite.load /etc/mods-enabled/rewrite.load
```

**Basic installation**

Here an basic installation in same way of Usual dev enviroment explanied scheme

- Create a workspace, (for example cogumelo_projects)
```
   mkdir cogumelo_projects
```
- Cd into
```  
   cd cogumelo_projects
```
- Checkout the Cogumelo version:
```
   svn checkout https://cogumelo.googlecode.com/svn/tags/(version) cogumelo_(version)
```
or if we want a the trunk dev version
```
   svn checkout https://cogumelo.googlecode.com/svn/trunk/ cogumelo_(version)
```
- Copy a dist installation script from cogumelo(version)/Script/c_utils(version).sh to cogumelo_projects root like this
```
   cp cogumelo_(version)/Scripts/c_utils_version.sh ./
```
- Execute it with 'create' option and follow instructions
```
   ./c_utils_(version).sh create
```