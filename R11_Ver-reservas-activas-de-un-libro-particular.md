|Nombre del escenario  |Ver reservas activas de un libro particular|                    
|----------------------|-------------------------------------------|
|**Precondición**|El libro que desea consultar existe|
|**Actor**  |Bibliotecario/Usuario Biblioteca|
|**Resumen**|Se muestran las reservas activas de un libro según su identificador.|   
||**Curso básico de eventos**|
||1. El bibliotecario/usuario ingresa al sistema indicando sus datos.|
||2. En la pestaña libros, elige el libro al que quiere revisar sus reservas.|
||3. En la página del libro, hace clic en la pestaña de reservas.|
|| 4. El sistema despliega las reservas activas del libro consultado|
|**Camino de excepción**  | 4. Falla en el sistema al recuperar los datos: Despliega mensaje de erros|