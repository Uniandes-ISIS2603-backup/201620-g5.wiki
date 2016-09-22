|Nombre del escenario  |Ver reservas activas de un libro particular|                    
|----------------------|-------------------------------------------|
|**Precondición**|El usuario tiene permisos para consultar el sistema, y libro que desea consultar existe|
|**Actor**  |Bibliotecario|
|**Resumen**|Se muestran las reservas activas de un libro según su identificador.|   
||**Curso básico de eventos**|
||1. El bibliotecario ingresa a la página de los libros|
||2. Ahí, elige el libro al que quiere revisar sus reservas activas (clic en editar del libro).|
||3. En la página del libro, hace clic en la pestaña de reservas.|
|| 4. El sistema despliega las reservas activas del libro consultado|
|**Camino de excepción**  | 4. Falla en el sistema al recuperar los datos: Despliega mensaje de erros|