##Filedata image server

### Formatos de URL

Para cargar la imagen según un perfil:

1. **/cgmlImg/{_filedataId_}/{_profileName_}/{_fileName_}.{_fileExt_}**
2. /cgmlImg/{filedataId}/{profileName}/{filedataId}.{fileExt}
3. /cgmlImg/{filedataId}/{profileName}[/.*]  _(realiza un redirect al caso 1)_


Para cargar la imagen original sin procesar:

1. /cgmlImg/{filedataId}/{fileName}.{fileExt}
2. /cgmlImg/{filedataId}/{filedataId}.{fileExt}
3. /cgmlImg/{filedataId}[/.*]  _(realiza un redirect al caso 1)_