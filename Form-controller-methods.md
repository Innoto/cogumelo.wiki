
__construct( string  $name = false, string  $action = false )  
Constructor. Establece el TokenId y, si se envian, el Name y Action del formulario

saveToSession()   
Guarda todos los datos importantes (serializados) en sesión


### Campos del Form

setField( string $fieldName, array $params = false  )  
Define un campo del formulario y, opcionalmente, con sus parámetros  
$params es opcional. Keys típicas: id, type, label, title, options, placeholder, size, cols, rows, multiple, readonly, ...

setFieldParam( string $fieldName, string $paramName, mixed $value )  
Establece un parámetro de un campo

setFieldValue( string $fieldName, mixed $fieldValue )  
Establece el valor de un campo

setFieldInternal( string $fieldName, string $paramName, mixed $value )  
Establece un parámetro interno en un campo. Estos parámetros nunca forman parte de la salida HTML del Form

setValidationRule( string $fieldName, string $ruleName, mixed $ruleParams = true  )  
Establece una regla de validación para un campo

loadArrayValues( array $dataArray )  
Carga los valores desde un array en el que coincidan la clave con un campo

definitionsToForm( array $definitions )   
Crea los campos pudiendo asignarles valor, atributos y las reglas en Form

isFieldDefined( string  $fieldName) : boolean  
Verifica si se ha definido un campo

removeField( string  $fieldName )   
Elimina un campo del formulario

removeValidationRule( string  $fieldName, string  $ruleName )   
Elimina una regla de un campo

removeValidationRules( string  $fieldName )  
Elimina todas las reglas de un campo

getFieldValue( string  $fieldName ) : mixed  
Recupera el valor de un campo

getValuesArray() : array  
Recupera los valores de todos los campos


### Gestionando errores

addFormError(string  $msgError, string  $msgClass = false)   
Añade un mensaje de error al formulario


addFieldError(string  $fieldName, string  $msgError)   
Añade un mensaje de error a un campo del formulario

addFieldRuleError(string  $fieldName, string  $ruleName, string  $msgError = false)   
Añade un mensaje de error a una regla de un campo del formulario


existErrors() : boolean  
Verifica si se han añadido errores al Form

existFieldErrors( string  $fieldName ) : boolean  
Verifica si se han añadido errores a un campo


### Eventos en el cliente

setSuccess( string  $successName, mixed  $successParam = true )   
Añade tareas para ejecutar en el navegador al finalizar bien el submit  
$successName: Nombre clave del suceso: accept, redirect, ...  
$successParam: Contenido del suceso: Msg, url, ...

removeSuccess( string  $successName = false )  
Elimina una o todas las tareas que se han definido para el navegador al finalizar bien el Submit  
$successName: Nombre clave del suceso: accept, redirect, ... De no indicarse, se eliminan TODOS

Eventos que se pueden declarar:

- onSubmitOk

>Valor: Nombre de una función javascript que soporte 1 parámetro ( idForm )  
Cuando: Se ha enviado el formulario y se ha procesado correctamente  
Acción: Se ejecuta la función indicada pasándole como parámetro el ID del Form: "laFuncionIndicada( idForm );"  

- jsEval

>Valor: Código javascript  
Cuando: Se ha enviado el formulario y se ha procesado correctamente  
Acción: Se ejecuta el código javascript introducido  

- accept

>Valor: Texto para mostrar en el "alert"  
Cuando: Se ha enviado el formulario y se ha procesado correctamente  
Acción: Se ejecuta un "alert" con el texto indicado  

- redirect

>Valor: URL  
Cuando: Se ha enviado el formulario y se ha procesado correctamente  
Acción: Se realiza una redirección por javascript con el valor indicado  

- reload

>Valor: true  
Cuando: Se ha enviado el formulario y se ha procesado correctamente  
Acción: Se realiza una recarga de la página  

- resetForm

>Valor: true  
Cuando: Se ha enviado el formulario y se ha procesado correctamente  
Acción: Se realiza un reset del formulario  

- onFileUpload

>Valor: Nombre de una función javascript que soporte 2 parámetros ( idForm, fieldName )  
Cuando: Se ha subido un fichero correctamente  
Acción: Se ejecuta la función indicada pasándole como parámetros el ID del Form y el nombre del campo: "laFuncionIndicada( idForm, fieldName );"  


Los eventos que dependen del mismo desencadenante se ejecutan en el orden que aparecen documentados.


### Obteniendo el HTML del FORM

getHtmlForm() : string  
Recupera todo el html y js que forman el form

getHtmlOpen() : string  
Recupera el html de la apertura del form


getHtmlFieldsArray(  $fieldNames = false ) : array  
Recupera el html de todos los campos del form (array por nombre de campo)

getHtmlClose() : string  
Recupera el html del cierre del form

getScriptCode() : string   
Recupera el html con el JS del form


### Procesando un SUBMIT

loadPostInput() : boolean  
Captura los datos enviados por el navegador, recupera parámetros del Form y le carga los input

validateForm() : boolean  
Verifica que se cumplen todas las reglas establecidas

processFileFields() : boolean  
Procesa los ficheros temporales del Form para colocarlos en su lugar definitivo y registrarlos


### Responder a un SUBMIT

getJsonError( mixed|false $moreInfo = false  ) : string  
Recupera un JSON de ERROR con los errores que hay que mostrar en el navegador  
$moreInfo: Se añade al json en 'moreInfo'

getJsonOk( mixed|false $moreInfo = false  ) : string  
Recupera un JSON de OK con los sucesos que hay que lanzar en el navegador  
$moreInfo: Se añade al json en 'moreInfo'

sendJsonResponse( mixed|false $moreInfo = false  ) : string  
Envía el JSON con el Ok o los errores al navegador  
$moreInfo: Se añade al json en 'moreInfo'


### Manejo de idiomas

public array $langAvailable  
Lista de idiomas disponibles

public string $langDefault  
Idioma por defecto

multilangFieldNames( string|array $fieldName ) : array  
Crea un array con los nombre del los campos para cada idioma
