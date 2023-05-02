Usuario->IU: IngresarCorreo

IU->Controller: EnviarCorreo

Controller-->Persistencia: VerificarCorreo

Controller-->IU:PedirContraseña

Usuario->IU:IngresarContraseña

IU->Controller:EnviarContraseña

Controller-->Persistencia:BuscarContraseña

Persistencia-->Controller: Contraseña

Controller->Controller:ValidarContraseña

Usuario->IU:SeleccionarServicio

IU->Controller: EnviarServicio

Controller-->Persistencia:VerificarServicio

Controller-->IU: PedirDatos

Usuario->IU:IngresarDatos

IU->Controller: EnviarDatos

Controller-->Persistencia: VerificarDisponibilidad

Controller->Persistencia: RegistrarReserva

Controller->Controller: CalcularSeña

Controller->IU: EnviarSeña

Usuario->IU:PagarSeña

IU->Controller:EnviarPagoSeña

Controller-->GatewayPago: VerificarPagoSeña

GatewayPago->Controller: VerificaciónPago

Controller->Persistencia: RegistrarPagoSeña

Controller->Persistencia:ConfirmarReserva
