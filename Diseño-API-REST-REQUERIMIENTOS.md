###**Implementación de los Servicios REST para los requerimientos R1, R14 y R15 de la aplicación Biblioteca del grupo de trabajo “G5”**

**Implementado por Santiago Múnera Dávila - sf.munera10@uniandes.edu.co**

**R1: Crear una sala para una biblioteca**

Método  |Path                |Acción                |Parámetros       |Cuerpo              |Retorno
--------|--------------------|----------------------|-----------------|--------------------|-------------------
**POST**|/salas/idBiblioteca|Lista de los registros de Biblioteca(READ)|||Colección de registros de Biblioteca
**GET**|/bibliotecas/:id|Obtiene los atributos de una instancia de Biblioteca(READ) que tiene identificado id|@PathParam id:Identificador del registro||Atributos de la instancia de Biblioteca  
**POST**|/bibliotecas|Crear una nueva instancia de la entidad Biblioteca(CREATE)||Atributos de la instancia de Biblioteca a crear|Instancia de Biblioteca creada, incluyendo su nuevo ID  
**PUT**|/bibliotecas/:id|Actualiza una instancia de la entidad Biblioteca(UPDATE)|@PathParam id:Identificador del registro|Objeto Json de Biblioteca|Instancia de Biblioteca actualizada 
**DELETE**|/bibliotecas/:id|Borra instancia de Biblioteca en el servidor(DELETE)|@PathParam id:Identificador del registro||    


La clase BibliotecaResource tendrá entonces los siguientes métodos:

Método  |Descripción                                      
--------|-------------------  
List&lt;BibliotecaDTO&gt; getBibliotecas( )|Retorna la lista de bibliotecas
BibliotecaDTO createBiblioteca( )|Crea una biblioteca con la información suministrada por parámetro
BibliotecaDTO getBiblioteca(int id)|Retorna la biblioteca identificada con id
BibliotecaDTO updateBiblioteca(int id,BibliotecaDTO b)|Actualiza la información de la biblioteca identificada con id
void deleteBiblioteca(int id)|Borra la biblioteca identificada por id