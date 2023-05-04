Usuario->UI:correo electronico

UI->Controller: VerificarCorreoElectronico(correo electronico)

Controller->Repositorio: VerificarCorreoElectronico(correo electronico)

Controller<--Repositorio: Correo electrónico existe (o no)

Usuario->UI: Contraseña

UI->Controller: VerificarContraseña(correo electronico, Contraseña)

Controller->Repositorio:BuscarContraseña(EMail)

Controller<--Repositorio:Contraseña
