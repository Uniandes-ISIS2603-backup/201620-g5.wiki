|Nombre del escenario  |Ver disponibilidad sala dada una fecha|                   
|----------------------|--------------------------------------|
|**Precondición**| El bibliotecario tiene permiso para acceder al sistema, y la sala existe.|
|**Actor**  |Bibliotecario|
|**Resumen**|Se muestra la disponibilidad de una sala dado un rango de fechas.|   
||**Curso básico de eventos**|
||1. El bibliotecario ingresa al sistema indicando sus datos.|
||2. Se dirige a la sección de disponibilidad salas.|
||3. Ingresa los datos (biblioteca, número sala -debería ser opcional-, fecha) que cumplan sus necesidades.|
|| 4. El sistema despliega los datos pertinentes a la disponibilidad según los parámetros indicados.|
|**Camino de excepción**  | 3. Los parámetros de búsqueda son invalidos (Fecha fuera de rango): Se despliega un mensaje de error informando que no se pudo acceder a la información|
||4. Si no hay disponibilidad, debería desplegar un mensaje informándolo|