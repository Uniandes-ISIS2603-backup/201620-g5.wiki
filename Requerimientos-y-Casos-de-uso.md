##Diagrama de casos de uso para el sistema de bibliotecas:

![](http://fotos.subefotos.com/9bca596d38b1f17aefd3c5de312c51fdo.jpg)

## Casos de uso por ACTORES
###Multiples
1. Reservar una sala, libro o video.
2. Prestar una sala, libro o video.

### Usuario de la Biblioteca
1. Registrarse a biblioteca.
4. Prestar un libro via correo.
5. Escribir una entrada en un blog.
6. Editar una entrada de un blog redactada por el.
7. Leer blogs de libros.
8. Pagar multas de un libro que debe.
9. pagar el envio del prestamo.
10. ver reservas y prestamos 
11. cancelar una reserva 

### Bibliotecario.
1. Ver reservas activas de un libro particular.
2. Ver los libros, videos y salas que estan en prestamo
4. ver disponibilidad de libros, salas y videos
5. Ver disponiblidad de un libro o un video en especifico.
6. registrar un nuevo usuario

### Administrador de biblioteca
1. crear y eliminar un blog de un libro
2. ver todos los usuarios.
3. editar un blog
4. ver todas las multas
5. Registrar un recuso a una biblioteca,o virtual.




Nombre del escenario  |Crear sala para una biblioteca                      
--------|-----------------------|------------------------------
Actor  |Bibliotecario/Administrador
Resumen|Ingresando el id de la biblioteca y los datos de una sala, el bibliotecario/administrador agrega una sala a una biblioteca      
       |**Curso básico de eventos**     
       | 
       |

Nombre del escenario  |Escribir una entrada en un blog                      
--------|-----------------------|------------------------------
Actor  |Usuario
Resumen|Después de que el usuario devuelve un libro, tiene la posibilidad de escribir su opinión en un blog asociado al libro entregado      
       |**Curso básico de eventos**     
       | 1.El usuario devuelve un libro
       | 2. El sistema le asigna permisos de escritura en el blog del libro entregado
       | 3. El Usuario escribe sobre su opinión sobre el libro
       | 4. El Usuario guarda su reseña del libro
       | 5. El sistema obtiene la reseña y los datos del usuario, y los guarda como una entrada del blog

Nombre del escenario  |Editar blog redactado                      
--------|-----------------------|------------------------------
Actor  |Usuario
Resumen|Después de haber escrito sobre el libro el usuario desea editar su reseña en el blog      
       |**Curso básico de eventos**     
       | 1. El Usuario coloca información sobre el libro del que escribo la reseña para poderlo buscar el blog
       | 2. El sistema busca, encuentra y despliega las opciones sobre el blog del libro deseado
       | 3. El Usuario selecciona su reseña
       | 4. El sistema despliega las pantalla para la edición de la reseña
       | 5. El Usuario edita su reseña y guarda la reseña
       | 6. El sistema guarda la nueva edición
       | 7. El sistema despliega la nueva página


Nombre del escenario  |Ver todos los blogs                   
--------|-----------------------|------------------------------
Actor  |Usuarios
Resumen|Cualquier Usuario desea ver cualquier blog  
       |**Curso básico de eventos**     
       | 1. Un usuario desea ver un blog cualquier de un libro
       | 2. El sistema despliega la pagina con todos los libros sobre los cuales se ha escrito
       | 3. El usuario selecciona el libro que desea
       | 4. El sistema despliega la página con toda la información del libro y con la opción de ver el blog sobre el libro
       | 5. El usuario selecciona la opción de ver blog
       | 6. El sistema despliega la página con todas las entradas escritas en ese blog. 


