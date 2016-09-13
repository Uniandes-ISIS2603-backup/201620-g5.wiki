|Nombre del escenario  |Ver reservas activas de un libro particular                      
|--------|-----------------------|------------------------------|
|**Actor**  |Bibliotecario/Usuario Biblioteca|
|**Resumen**|Se muestran las reservas activas de un libro según su identificador.|   
||**Curso básico de eventos**|
||1. El bibliotecario/usuario ingresa al sistema indicando sus datos.|
||2. Se dirige a la sección de reservas.|
||3. Ingresa los datos (identificador por ahora) del libro que desea consultar.|
|| 4. El sistema despliega las reservas activas del libro consultado|
|**Camino de excepción**  | 3. Los datos del libro son invalidos: Se despliega un mensaje de error informando que no se pudo acceder a la información|