###**Implementación de los Servicios REST para los requerimientos R1, R14 y R15 de la aplicación Biblioteca del grupo de trabajo “G5”**

**Implementado por Santiago Múnera Dávila - sf.munera10@uniandes.edu.co**

**R1: Crear una sala para una biblioteca**

Método  |Path                |Acción                |Parámetros       |Cuerpo              |Retorno
--------|--------------------|----------------------|-----------------|--------------------|-------------------
**POST**|/salas/:idBiblioteca|Crear una nueva instancia de la entidad Sala(CREATE)|@PathParam idBiblioteca:Identificador del registro de biblioteca|Atributos de la instancia de Sala a crear|Instancia de Sala creada, incluyendo su nuevo ID. Objeto JSON de Sala.

La clase SalaResource tendrá entonces el siguiente método que cumple el requerimiento:

Método  |Descripción                                      
--------|-------------------  
SalaDTO createSalaDeBiblioteca(int idBiblioteca, SalaDTO sala)|Crea una sala con la información suministrada por parámetro

**R15: Crear una multa para un usuario**

Método  |Path                |Acción                |Parámetros       |Cuerpo              |Retorno
--------|--------------------|----------------------|-----------------|--------------------|-------------------
**POST**|/salas/:idBiblioteca|Crear una nueva instancia de la entidad Sala(CREATE)|@PathParam idBiblioteca:Identificador del registro de biblioteca|Atributos de la instancia de Sala a crear|Instancia de Sala creada, incluyendo su nuevo ID. Objeto JSON de Sala.

La clase MultaResource tendrá entonces el siguiente método que cumple el requerimiento R15: 

Método  |Descripción                                      
--------|-------------------  
List&lt;BibliotecaDTO&gt; getBibliotecas( )|Retorna la lista de bibliotecas
BibliotecaDTO createBiblioteca( )|Crea una biblioteca con la información suministrada por parámetro
BibliotecaDTO getBiblioteca(int id)|Retorna la biblioteca identificada con id
BibliotecaDTO updateBiblioteca(int id,BibliotecaDTO b)|Actualiza la información de la biblioteca identificada con id
void deleteBiblioteca(int id)|Borra la biblioteca identificada por id