Proyecto gestión gastos

El objetivo es crear un programa que controle los gastos de los usuarios.

la versión 0,5

El usuario entrará en el programa, y tendrá la opción de login o crear cuenta.
Opción A: Login. Sout "Por favor, introduce tus datos" (a través de java.utils.Scanner + String System.out.println("") + scanner.nextLine) 
Introducirá su Usuario y Contraseña con tres intentos (mediante un while).
* -Si es correcto, se le dará paso a su menú de Gestión de Gastos.
* -Si no es correcto (el Usuario o la Contraseña) durante los tres primeros intentos, aparecerá el mensaje: "Error, vuelve a intentarlo"
* -Si no es correcto (el Usuario o la Contraseña) una vez pasados los tres primeros intentos, aparecerá el mensaje: "Error, espere 30 seg."


Opción B: CrearCuenta
Se le solicitará la siguiente información para crear un nuevo usuario:
* -Nombre de usuario deseado. //En siguientes versiones podríamos añadir una validación o solicitar una mayúscula, número...
* -La contraseña se generará automáticamente a través de métodos .Random .


Una vez Logeados, se le dará paso a su menú de Gestión de Gastos. 

Versión 0,6

En este apartado, las opciones serán las siguientes:

* -Añadir nuevo gasto introduciendo: nombre del gasto, fecha y cantidad.
* -Modificar gasto pudiendo modificar los campos: nombre del gasto, fecha y/o cantidad.
* -Borrar gasto.
* -Listar gastos imprimiendo nombre, fecha y cantidad.
* -Salir (investigar cómo salir).

