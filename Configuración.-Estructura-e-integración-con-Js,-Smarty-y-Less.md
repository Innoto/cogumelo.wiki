##Definiendo la estructura de la configuración

###Métodos

**En codigo Cogumelo:**
* Cogumelo::setSetupValue( 'modName:level1:level2', $value );
* $value = Cogumelo::getSetupValue( 'modName:level1:level2' );

**En ficheros de setup (Cogumelo aún no estaría cargado):**
* cogumeloSetSetupValue( 'modName:level1:level2', $value );
* $value = cogumeloGetSetupValue( 'modName:level1:level2' );

**Constantes definidas ANTES del setup (en index.php):**
* WEB_BASE_PATH - Apache DocumentRoot
* PRJ_BASE_PATH - Project Path (Normalmente contiene: app, httpdocs, formFiles, ...)
* APP_BASE_PATH - App Path (Normalmente es app dentro de PRJ_BASE_PATH)

###Normas de estilo

**Nombres:**
* Iniciar con mod:nombreModulo: para configuración de módulos
* Fuera de módulos, de forma general, usaremos tema:subtema:variable
* Usar nombres finalizados en "Path" (variablePath) para rutas

**Valores:**
* Las rutas NO finalizan en /
* Las URL NO finalizan en /


##Integración con Js, Smarty y Less (Template y Mediaserver)

**Javascript:**

Cogumelo::getSetupValue( 'mod:mediaserver:publicConf:javascript' ) pasa a ser
* cogumelo.publicConf.{globalVars}
* cogumelo.publicConf.{setupFields} // Cambiando ':' por '_'
* cogumelo.publicConf.{vars}

**Smarty:**

Cogumelo::getSetupValue( 'mod:mediaserver:publicConf:smarty' ) pasa a ser
* $cogumelo.publicConf.{globalVars}
* $cogumelo.publicConf.{setupFields} // Cambiando ':' por '_'
* $cogumelo.publicConf.{vars}

**Less:**

Cogumelo::getSetupValue( 'mod:mediaserver:publicConf:less' ) pasa a ser
* cogumelo_publicConf_{globalVars}
* cogumelo_publicConf_{setupFields} // Cambiando ':' por '_'
* cogumelo_publicConf_{vars}

**Notas:**

1. En Less no estarán disponibles los datos que tengan formato de array hash.
1. Los datos que se crean en tiempo de ejecución solo están disponibles si Less se compila en cliente.


