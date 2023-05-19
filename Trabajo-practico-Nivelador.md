![Diuagrama_en_progreso](https://user-images.githubusercontent.com/112295039/235773012-10b607cb-d0ee-44a7-990e-61484151dfa6.png)

Descripcion de CU Identificar Usuario
```
1. El caso de uso comienza cuando un guia desea ingresar con su cuenta de email y correo para utilizar el sistema.
2. Se solicita correo electronico.
3. Se valida que el correo electronico exista en el sistema y existe. | 3.1 El Correo electronico no existe. Se cancela CU.
4. Se solicita la contraseña.
5. Se valida que la contraseña ingresada coincida con la vinculada a la cuenta y coincide. | 4.1 La contraseña no coincide. Se cancela CU.
6. Fin del CU.
```
Descripcion de CU Registrar Guia
```
1. El CU comienza comienza cuando una persona desea registrarse como un nuevo guia.
2. Se solicita los datos personales del guia, cuit/cuil, correo electronico,  y contraseña.
3. Se valida el cuit/cuil en AFIP y es un cuit/cuil valido. Obteniendo los datos necesarios vinculados (nombre, apellido, direccion) | 3.1 El cuil/cuit ingresado no es valido. Se cancela el CU.
4. Se genera una nueva instancia en guia con todos los datos asociados.
5. Fin de CU. 