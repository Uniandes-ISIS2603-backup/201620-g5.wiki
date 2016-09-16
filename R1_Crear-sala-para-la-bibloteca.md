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