##Filedata image server

### Formatos de PERFIL

Los perfiles se declaran en el fichero de configuración 'filedataImageProfiles.php'

    **profileName**' => array(
      **width**' => _{**pxWidth**}_,
      **height**' => _{**pxWeight**}_
    )

Parámetros opcionales:
  '**cut**' - default: true
  '**enlarge**' - default: true


### Formatos de URL

Para cargar la imagen según un perfil:

1. /cgmlImg/_{**filedataId**}_/_{**profileName**}_/_{**fileName**}_._{**fileExt**}_
2. /cgmlImg/_{**filedataId**}_/_{**profileName**}_/_{**filedataId**}_._{**fileExt**}_
3. /cgmlImg/_{**filedataId**}_/_{**profileName**}_[_/.*_]  _(realiza un redirect al caso 1)_


Para cargar la imagen original sin procesar:

1. /cgmlImg/_{**filedataId**}_/_{**fileName**}_._{**fileExt**}_
2. /cgmlImg/_{**filedataId**}_/_{**filedataId**}_._{**fileExt**}_
3. /cgmlImg/_{**filedataId**}_[_/.*_]  _(realiza un redirect al caso 1)_

