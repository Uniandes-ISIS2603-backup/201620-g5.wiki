|Nombre del escenario  |Ver prestamos activos de un libro particular                      
|--------|-----------------------|------------------------------|
|**Actor**  |Bibliotecario|
|**Resumen**|Se muestran los prestamos activos de un libro según su identificador.|   
||**Curso básico de eventos**|
||1. El bibliotecario ingresa al sistema indicando sus datos.|
||2. Se dirige a la sección de prestamos activos.|
||3. Ingresa los datos (identificador por ahora) del libro que desea consultar.|
|| 4. El sistema despliega los prestamos activos del libro solicitado|
|**Camino de excepción**  | 3. Los datos del libro son invalidos: Se despliega un mensaje de error informando que no se pudo acceder a la información|