En cada módulo de Cogumelo se pueden definir reglas para tomar el control de ciertas URLs.

Normalmente gestionaremos desde la aplicación las URLs que no son capturadas por otros módulos.

Para indicar a Cogumelo que hacer con las URLs no usadas disponemos de las siguientes opciones de configuración:

### urlAliasController:classFile
Indicamos la ruta absoluta de un fichero PHP que tiene que contener la definición de una clase **UrlAliasController** con un método **getAlternative** que recibe como parámetro la URL.

Este método puede devolver FALSE o un array que contiene:
- **url**: URL que reemplaza a la recibida
- **code**: La forma de manejar la URL indicada. ( 'alias', 301, 302, 30* )

Con code='alias', no se realiza una redirección y se carga el contenido de la nueva URL  
En el resto de los casos, se realiza una redirección con una cabecera HTTP con el código indicado

### urlError404:view
Indicamos la clase y el view que se carga para mostrar el aviso de Error404 con el siguiente formato:
**NombreDeLaClase::nombreDelMetodo**

Cuando se produzca un Error404 se lanza ese método.

Es importante que dicho método envíe una cabecera HTTP 404 para la correcta interpretación de la situación en los clientes

