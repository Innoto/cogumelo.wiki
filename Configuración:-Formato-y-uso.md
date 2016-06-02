# Definiendo la estructura de la configuración y su integración con Js, Smarty e Less

##Métodos

****En codigo Cogumelo:
* Cogumelo::setSetupValue( 'modName:level1:level2', $value );
* $value = Cogumelo::getSetupValue( 'modName:level1:level2' );

****En ficheros de setup (Cogumelo aún no estaría cargado):
* cogumeloSetSetupValue( 'modName:level1:level2', $value );
* $value = cogumeloGetSetupValue( 'modName:level1:level2' );

****Valores definidos ANTES del setup:
* WEB_BASE_PATH - Apache DocumentRoot (declarado en index.php)
* APP_BASE_PATH - App Path (declarado en index.php)
* SITE_PATH - App Path (declarado en index.php)
* IS_DEVEL_ENV - Indica si estamos en el entorno de desarrollo (declarado en setup.php)

##Normas de estilo

****Nombres:
* Iniciar con mod:nombreModulo: para configuración de módulos
* Fuera de módulos, de forma general, usaremos tema:subtema:variable
* Usar nombres finalizados en "Path" (variablePath) para rutas

****Valores:
* Las rutas NO finalizan en /
* Las URL NO finalizan en /


##Template y Mediaserver - Incrustando ciertos datos automáticamente

****Javascript:

Cogumelo::getSetupValue( 'mod:mediaserver:publicConf:javascript' )

pasa a ser:

cogumelo.publicConf.{globalVars}
cogumelo.publicConf.{setupFields} // Cambiando ':' por '_'
cogumelo.publicConf.{vars}
cogumelo.publicConf.*

****SMARTY:

Cogumelo::getSetupValue( 'mod:mediaserver:publicConf:smarty' )

pasa a ser:

$cogumelo.publicConf.{globalVars}
$cogumelo.publicConf.{setupFields} // Cambiando ':' por '_'
$cogumelo.publicConf.{vars}
$cogumelo.publicConf.*

****LESS:

Cogumelo::getSetupValue( 'mod:mediaserver:publicConf:less' )

pasa a ser:

cogumelo_publicConf_{globalVars}
cogumelo_publicConf_{setupFields} // Cambiando ':' por '_'
cogumelo_publicConf_{vars}

****Notas:  
1. En Less no estarán disponibles los datos que tengan formato de array hash.
2. Los datos que se crean en tiempo de ejecución solo están disponibles si Less se compila en cliente.
