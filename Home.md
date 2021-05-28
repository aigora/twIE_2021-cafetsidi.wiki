#  Wiki de cafetsidi.
## Resumen del funcionamiento del programa
Lo primero que hace el programa es presentar dos opciones: cliente y administrador. Si se entra como cliente, las acciones disponibles serán realizar un pedido ó consultar el menú de la cafetería. Si se entra como administrador se podrán ver los pedidos anteriores.
## Cliente 
### Realizar pedido
Te da la opción de elegir si quieres una bebida, un suplemento para dicha bebida, o si quieres comida. Si decides que sí quieres, te presenta las opciones para elegir, con el precio de cada opción indicado. Las variables que se utilizan para asignar dichas elecciones son usadas por la función que calcula el precio total del pedido. Al final de esta etapa se muestra en pantalla un resumen del pedido, con el número del artículo de cada sección (bebida, suplemento y bebida) que se ha seleccionado y el precio a pagar por el pedido. 
### Consultar menú
Abre un fichero tipo .txt que contiene el menú. Dicho fichero se lee y posteriormente se imprime en pantalla el contenido del fichero. 

## Administrador
Para poder acceder a la parte del administrador, tendremos que introducir el usuario y la contraseña asignada a dicho usuario. Esto se realiza leyendo un fichero de tipo .txt que incluye los usuarios válidos y las contraseñas asignadas a dichos usuarios. Si se falla al introducir el usuario o al introducir la contraseña, el contador de intentos incrementa su valor en una unidad hasta llegar a 3, momento en el que se cerrará el programa ya que se ha llegado al límite de intentos. Si no se llega a ese límite, entramos a la parte del administrador, que nos permitirá visualizar los pedidos anteriores, que se realizará mediante la lectura e impresión en pantalla de los datos del fichero "Pedidos.txt", en el cual se van añadiendo los datos de los pedidos según se van realizando. 
****Aclaración
La variable "nombre" de la estructura "personal" no influye en el código. Lo hemos añadido para asignarle a cada persona un usuario y una contraseña, y así darle más realismo al proyecto. 

