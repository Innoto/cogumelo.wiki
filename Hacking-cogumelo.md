## Común
* Tabs non, 2 espazos
* "Delimitadores de bloque SEMPRE.
* Apertura en liña de definición con 1 espazo antes de abrir bloque.
*   Contido tabulado.
* Peche en liña baleira con comentario indicando a apertura se o contido ten máis de 20 liñas."
* Límite de 100 caracteres por liña
* Sempre rematar cada liña de código con ; sen espazos antes ou despois
* Cando rompemos liñas con operadores, o operador vai o final de cada liña.
* Comillas simples para os textos, salvo en HTML (valores de atributos) que se recomendan comillas dobres.
* "Espazos antes e despois de operadores. Excepción: índices de array [5]
* Operadores unarios (!, ++, --) sin separación da variable.
* A , e ; sen espazos antes.
* O : de unha propiedade/atributo vai sen espazo do lado do nome e con espazo do lado do valor.
* En operadores ternarios, ? e : con espazo a ambos lados.
* Os construtores baleiros, sen espazos dentro ({}, [], fn())"
* Declarar tódalas variables e constantes sempre o principio.
* Entre o nome de unha función ou elemento da linguaxe (for, if, foreach, ...) e o parentesis, non poñemos espacios.

## Nomes
* Inicial con letra minúscula e non numero.
* "Marcar as palabras que forman un nome composto con maiúsculas (lowerCamelCase).

* Casos expeciales:
* Programando, as clases ou construtores empezan por maiúscula (PascalCase). O ficheiro da clase terá o mesmo nome.
* As constantes, todo maiúsculas e separando con _ : CONSTANT_NAME
* As URL en minúsculas e con guións -"
* Funcións/Métodos: Usar is, has, set, get, remove para axudar e ver operacións típicas
* Nome en plural en caso de arrays
* Os TAGs HTML e atributos HTML ou css sempre en minúsculas

## PHP
* Usar apertura completa: <?php ... ?>
* "Cabeceira de funcións/métodos
```
  /*
   * Descrición cortiña.
   * @param TYPE $paramName The parameters that receives a function
   * @return TYPE O que a funcion devolve
   * @global TYPE $globalVarName
   */
```
* TYPE: int, string, bool, array, ..., ou ""mixed"""
* Comparacións con === e !==
* Usar isset($var) ou !empty($var) en lugar de if($var)

## JS
* cogumelo.js: Variables, constantes e métodos Cogumelo
* "http://en.wikipedia.org/wiki/JSDoc
* http://usejsdoc.org/
* http://www.2ality.com/2011/08/jsdoc-intro.html
* http://www.jshint.com/docs/#options??? Automatically JSHint files before Git commit
* http://jsperf.com

* ECMAScript 5 Compatibility: http://kangax.github.io/compat-table/es5/"
* Comentarios: JSDoc, similar a PHP
* Para referenciar a this usamos var _this = this;
* "Poñer nomes na creación de funcións inda que se asignen a variables. Pode ser util para debug/trace.
` var pepe = function pepe(msg) {`
   `console.log(msg);`
 `};"`
* Se unha variable é un obxecto Jquery, o nome ten que empezar por $ (ex. $nome)



## HTML
* Como regra xeral, non usar IDs
* "HTML5:
* <!DOCTYPE html>
* <meta charset=""utf-8"">"
* Non poñer peches forzados: <br>, non <br />.
* Intentar usar cada elemento para o que foi creado. Ex: Non usar div para meter un enlace con JS.
* Usar os alt e title nos contidos multimedia.
* Indicar idioma sempre que se poida <html lang="en-us">
``` 
 <meta http-equiv="X-UA-Compatible" content="IE=Edge">
 <link rel=""stylesheet"" href=""code-guide.css"">
 <script src=""code-guide.js""></script>
 <style> /* ... */</style>
```
* "??? Orden de declaración dos atributos:
* id, class, name, rel,
* src, for, type, href,
* title, alt"
* Os atributos bolean non necesitan ter valor.


## CSS
* reset.css + cogumelo.css: Reset + Inicializacións
* box-sizing: border-box;
* Un selector/atributo por liña
* atributo: valor;
* z-index pequenos, de 10 en 10.
* Maquetar sempre do máis xenérico o detalle.
* Intentar usar atributos resumidos.
* Tamaño de fontes con px pero usando LESS con vaiables.
* "Ordenando atributos:
* Posición: position, float, clear, top, right, bottom, left, direction, z-index
* Contedor (box model): display, [(max|min)-]height, [(max|min)-]width, margin, padding, border, box-sizing.
* Fondos: background
* Fontes: color, font*, text-*, ...
* Resto"
* Os 0 (cero) non teñen unidades (px, em, ...)
 "Excepción para cousas moi simples
```
 .selector-1 { width: 10%; }
 .selector-2 { width: 20%; }
 .selector-3 { width: 30%; }
```
* Valores Hex. en minúsculas e completos (#aabbcc en lugar de #abc) para facilitar as busquedas
* "Atributos específicos de navegadores, agrupados (son copias) antes do xenérico:

```
  -moz-box-sizing: border-box; 
  -ms-box-sizing: border-box; 
  -webkit-box-sizing: border-box;
  box-sizing: border-box;
```

* Faremomo con LESS"
* NON usar !important
* Crossbrowsing en ficheiros separados
* Clases especificas para operar desde JavaScript: js-*
* Como imos usar LESS, non usaremos class="btn btn-primary" porque xa o segundo será unha extensión do primeiro
* Non usar comillas en URIs (url()). 
* Non usar @import Usamos LESS e empaquetado
* "Floats e clearfix

* Hai que ter un clearfix para usar cos elementos con float nos que sexa posible.

```
 .clearfix:before,
 .clearfix:after {
   display: table;
   content: """";
 }

 .clearfix:after { clear: both; }
```

* Declarar sempre type nos <button>
* IE9 ou anteriores non soportan mais de 4,096 selectores por css nin máis de 31 css ou <style></style>
* Usar width: 100%; en bloques absolute ou fixed é o mesmo que left: 0; e right: 0; Escoller un e non mesturar ;-)
