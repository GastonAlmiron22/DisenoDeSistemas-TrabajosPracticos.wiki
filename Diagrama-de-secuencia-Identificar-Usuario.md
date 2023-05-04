Usuario->UI:correo electronico

UI->Controller: VerificarCorreoElectronico(correo electronico)

Controller->Repositorio: VerificarCorreoElectronico(correo electronico)

Controller<--Repositorio: Correo electrónico existe (o no)

alt Correo no valido
UI <-- Controller: Mensaje de error

else
UI <-- Controller: siguiente pantalla

Usuario->UI: Contraseña

UI->Controller: VerificarContraseña(correo electronico, Contraseña)

Controller->Repositorio:BuscarContraseña(Email)

Controller<--Repositorio:Contraseña

alt Correo no valido
UI <-- Controller: Mensaje de error

else
UI <-- Controller: pantalla inicio(tipo de usuario)
