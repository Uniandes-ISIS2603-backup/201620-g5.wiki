###**Welcome to the g5 wiki!**

### Integrantes del Grupo
Numero  |Nombre                 |Correo                       
--------|-----------------------|------------------------------
1(líder)|David Patiño |d.patino12@uniandes.edu.co
2   |Carlos González       |ce.gonzalez13@uniandes.edu.co 
3   |Santiago Rojas Herrera      |s.rojas19@uniandes.edu.co 
4   |Juan Sebastian Prieto |js.prieto10@uniandes.edu.co
5   |Santiago Múnera |sf.munera10@uniandes.edu.co

###**DIAGRAMA DE CLASES DE LA APLICACION BIBLIOTECA DEL GRUPO DE TRABAJO "G5"**








![](https://api.genmymodel.com/projects/97969647-fc1a-4269-af27-dbab74a144b0/diagrams/_rXkEUl2yEeaQF8q9ZsVYhQ/jpeg)















###**Implementación de los Servicios REST para el recurso “Biblioteca” de la aplicación Biblioteca del grupo de trabajo “G5”**


El grupo requiere diseñar servicios REST para una aplicación que maneja información

básica y servicios ofrecidos por bibliotecas dentro de la ciudad de Bogotá. Para ello

debe implementar requerimientos como: crear una biblioteca, obtener todas las

bibliotecas, obtener una biblioteca dado su identificador, cambiar la información de una

biblioteca dado un identificador y borrar una biblioteca dado su identificador.


Método  |Path                |Acción                |Parámetros       |Cuerpo              |Retorno
--------|--------------------|----------------------|-----------------|--------------------|-------------------
**GET**|/bibliotecas|Lista de los registros de Biblioteca(READ)|||Colección de registros de Biblioteca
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


###**Implementación de los Servicios REST para el recurso “Usuario” de la aplicación Biblioteca del grupo de trabajo “G5”**

**USUARIO**

|     Método  |      URI    |    Acción  |   Parámetros |    Cuerpo  |  Retorno    |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| **GET**   | /admin | Obtener la informacion de los usuarios |  |    | Lista de usuarios |
| **GET**   | /admin/:nombre | Obtener la informacion del usuario   | @PathParam nombre: nombre del usuario |   | Atributos del usuario |
| **POST** | /admin/:nombre | Crear un nuevo usuario |  | Atributos del nuevo usuario | Instancia del usuario creado
| **PUT** | /admin/:nombre | Modifica la informacion del usuario (UPDATE) | @PathParam nombre: nombre del usuario |   | Atributos del usuario despues de su modificacion  | 
| **DELETE** | /admin/:nombre | Borrar la informacion del usuario (DELETE) | @PathParam nombre: nombre del usuario |   |   | 


###**Implementación de los Servicios REST para el recurso “Reserva” de la aplicación Biblioteca del grupo de trabajo “G5”**

**USUARIO**

|     Método  |      URI    |    Acción  |   Parámetros |    Cuerpo  |  Retorno    |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| **GET**   | /Reservas | Obtener la informacion de todas las reservas |  |    | Lista de las reservas |
| **GET**   | /Reservas/:idReserva | Obtener la informacion de la reserva  | @PathParam idReserva: id de la reserva  |   | Atributos de la reserva |
| **POST** | /Reservas| Crear una nueva reserva |  | Atributos de la nueva reserva| Instancia de la nueva reserva
| **PUT** | /Reservas/:idReserva | Modifica la informacion la reserva  (UPDATE) | @PathParam idReserva: id de la reserva |   | Atributos de la reserva que se modifico  | 
| **DELETE** | /Reservas/:idReserva | Borrar la informacion de la reserva (DELETE) | @PathParam idReserva: id de la reserva |   |   | 

