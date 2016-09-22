|Nombre del escenario  |Ver prestamos activos de un libro particular|                      
|----------------------|--------------------------------------------|
|**Precondición**| El libro existe y el usuario tiene permisos para acceder a la información|
|**Actor**  |Bibliotecario|
|**Resumen**|Se muestran los prestamos activos de un libro según su identificador.|   
||**Curso básico de eventos**|
||1. El bibliotecario se dirige a la pestaña de libros.|
||2. Ahí, selecciona el libro al que le interesa conocer sus prestamos activos. (clic en botón editar del libro)|
||3. En esta, selecciona la pestaña de prestamos activos.|
|| 4. El sistema despliega los prestamos activos del libro solicitado.|
|**Camino de excepción**  | 4. Fallo al recuperar los datos: Se muestra un mensaje de error.|