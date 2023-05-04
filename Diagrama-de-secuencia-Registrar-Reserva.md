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
