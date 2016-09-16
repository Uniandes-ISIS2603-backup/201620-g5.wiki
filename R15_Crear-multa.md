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