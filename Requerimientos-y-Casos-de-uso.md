##Diagrama de casos de uso para el sistema de bibliotecas:

![](http://fotos.subefotos.com/9bca596d38b1f17aefd3c5de312c51fdo.jpg)


|Id| Caso de Uso| Asignado a|
|---|-----------|-----------|
|R1 |[R1_Crear sala para la biblioteca](R1_Crear sala para la bibloteca)|Santiago Múnera Dávila |
|R2 |[R2_Reservar una sala](R2_Reservar una sala)|David Patiño |
|R3 |[R3_Reservar un libro](R3_Reservar un libro)|David Patiño |
|R4 |[R4_Reservar un video](R4_Reservar un video)|David Patiño |
|R5 |[R5_Escribir una entrada en un blog](R5_Escribir una entrada en un blog)|Juan Sebastian Prieto|
|R6 |[R6_Editar una entrada de un blog redactada por el](R6_Editar una entrada de un blog redactada por el)|Juan Sebastian Prieto 
|R7 |[R7_Veer blogs de libros](R7_Veer blogs de libros)|Juan Sebastian Prieto
|R8 |[R8_Prestar una sala](R8_Prestar una sala)|Carlos González|
|R9 |[R9_Prestar un libro](R9_Prestar un libro)|Carlos González |
|R10 |[R10_Prestar un video](R10_Prestar un video)|Carlos González |
|R11| [R11_Ver reservas activas de un libro particular](R11_Ver reservas activas de un libro particular)|Santiago Rojas Herrera |
|R12| [R12_Ver prestamos activos de un libro particular](R12_Ver prestamos activos de un libro particular)|Santiago Rojas Herrera |
|R13| [R13_Ver disponibilidad sala dada una fecha](R13_Ver disponibilidad sala dada una fecha)|Santiago Rojas Herrera |
|R14 |[R14_Regresar un libro](R14_Regresar un libro)|Santiago Múnera Dávila |
|R15 |[R15_Crear multa](R15_Crear multa)|Santiago Múnera Dávila |

## Casos de uso por ACTORES

### Usuario de la Biblioteca
2. R2_Reservar una sala.
3. R3_Reservar un libro.
4. R4_Reservar un video.
5. R5_Escribir una entrada en un blog
6. R6_Editar una entrada de un blog redactada por él.
7. R7_Ver blogs de libros a los que puede acceder.
8. R8_Pedir prestada una sala.
9. R9_Pedir prestado un libro.
10. R10_Pedir prestado un video.
11. R11_Ver reservas activas de un recurso en particular.
12. R12_Ver prestamos activos de un recurso en particular.
13. R13_Ver disponibilidad de una sala dada una fecha.
14. R14_Regresar un libro

### Bibliotecario.
1. R1_Crear sala para biblioteca.
2. R2_Reservar una sala.
3. R3_Reservar un libro.
4. R4_Reservar un video.
5. R5_Escribir una entrada en un blog
6. R6_Editar una entrada de un blog redactada por él.
7. R7_Ver blogs de libros.
8. R8_Pedir prestada una sala.
9. R9_Pedir prestado un libro.
10. R10_Pedir prestado un video.
11. R11_Ver reservas activas de un recurso en particular.
12. R12_Ver prestamos activos de un recurso en particular.
13. R13_Ver disponibilidad de una sala dada una fecha.
14. R14_Regresar un libro
15. R15_Crear multa

### Administrador de biblioteca
1. R1_Crear sala para biblioteca.
2. R2_Reservar una sala.
3. R3_Reservar un libro.
4. R4_Reservar un video.
5. R5_Escribir una entrada en un blog
6. R6_Editar una entrada de un blog redactada por él.
7. R7_Ver blogs de libros.
8. R8_Pedir prestada una sala.
9. R9_Pedir prestado un libro.
10. R10_Pedir prestado un video.
11. R11_Ver reservas activas de un recurso en particular.
12. R12_Ver prestamos activos de un recurso en particular.
13. R13_Ver disponibilidad de una sala dada una fecha.
14. R14_Regresar un libro
15. R15_Crear multa


Nombre del escenario  |Crear sala para una biblioteca                      
--------|-----------------------|------------------------------
Actor  |Bibliotecario/Administrador
Resumen|Ingresando el id de la biblioteca y los datos de una sala, el bibliotecario/administrador agrega una sala a una biblioteca      
       |**Curso básico de eventos**     
       | 1. El bibliotecario/administrador ingresa al sistema indicando sus datos
       | 2. El sistema despliega cada una de las posibilidades del sistema.
       | 3. El bibliotecario/administrador indica que quiere crear una sala para una biblioteca existente
       | 4. El sistema solicita ingresar la información del id de la biblioteca y los datos de la sala a agregar
       | 5. El bibliotecario/administrador ingresa idBiblioteca=7, idRecurso = 15, id =3, idBiblioteca=7, estaOcupada = false, nombre = "Sala 3", capacidad = 10 
       | El sistema añade a la lista de salas general una nueva sala a la biblioteca con id=7. Esta sala es la tercera de la biblioteca ("id = 3", "nombre = sala 3"), tiene capacidad de 10 personas y está vacía. 
Camino de excepción  | en el paso 5. si el usuario ingresa id = 2, el sistema regresa una excepción de que el id de la sala ya es existente, pide reingreso de la información. Lo mismo pasa para un idRecurso ya existente.


Nombre del escenario  |Regresar un libro                      
--------|-----------------------|------------------------------
Actor  |Bibliotecario/Administrador/Usuario
Resumen|Ingresando el idRecurso(asociado con un libro), el idUsuario que retorna el libro y la fechaEntrega; se actualiza el prestamo del libro a noActivo(es decir que el prestamo ha finalizado). Si la fecha de entrega es después a la fecha final del prestamo, se genera una multa para el Usuario.    
       |**Curso básico de eventos**     
       | 1. El bibliotecario/administrador ingresa al sistema indicando sus datos
       | 2. El sistema despliega cada una de las posibilidades del sistema.
       | 3. El bibliotecario/administrador/usuario indica que quiere regresar un libro en la lista de prestamos
       | 4. El sistema solicita ingresar la información del id del recurso del libro, el idUsuario de quien lo retorna y la fecha de entrega de la devolución.
       | 5. El bibliotecario/administrador/usuario ingresa idUsuario=1, idRecurso = 1, fechaEntrega = "30-Dic-2000" 
       | 6. El sistema actualiza el prestamo a no activo con el IdUsuario asociado, pero debido a que la fechaEntrega es después a la fecha final de ese prestamo, el sistema agrega una multa asociada con el idUsuario. 
       | 7. El bibliotecario/administrador/usuario ingresa idUsuario=1, idRecurso = 1, fechaEntrega = "30-Dic-1996"
       | 8. El sistema actualiza el prestamo a no activo con el IdUsuario asociado.
Camino de excepción  | en el paso 5. si el usuario ingresa idUsuario=1 y idRecurso=2, el sistema regresa una excepción de que el idUsuario y el idrecurso no coinciden en el mismo prestamo que el susuario realizó.


Nombre del escenario  |Crear multa a usuario                    
--------|-----------------------|------------------------------
Actor  |Bibliotecario/Administrador
Resumen|Ingresando el idUsuario, y los datos de la multa; se crea una multa asociada al id de usuario.
       |**Curso básico de eventos**     
       | 1. El bibliotecario/administrador ingresa al sistema indicando sus datos
       | 2. El sistema despliega cada una de las posibilidades del sistema.
       | 3. El bibliotecario/administrador indica que quiere crear una multa para un usuario 
       | 4. El sistema solicita ingresar la información del id del usuario, el id de multa, id de biblioteca, el id del recurso con el se relaciona la multa, el costo de la multa (base:1500) y la fecha en la que se crea la multa. 
       | 5. El bibliotecario/administrador ingresa idUsuario=1, idRecurso = 1, fecha = "30-Dic-2000", id=1, el idBiblioteca=1, costo =1500.  
       | 6. El sistema añade una multa a la lista general de multas que se asocia con un usuario. el idMulta no es único.


Nombre del escenario  |Escribir una entrada en un blog                      
--------|-----------------------|------------------------------
Actor  |Usuario
Resumen|Después de que el usuario devuelve un libro, tiene la posibilidad de escribir su opinión en un blog asociado al libro entregado      
       |**Curso básico de eventos**     
       | 1. El usuario devuelve un libro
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


