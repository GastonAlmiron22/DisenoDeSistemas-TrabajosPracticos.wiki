title Registrar Reserva

Usuario->IU:selectService

IU->Controller:getTopServices()

Controller->Persistencia:getTopServices()

Usuario->IU:serviceType,date,numberOfPeople

IU->Controller:getServiceList(serviceType, date,numberOfPeople)

Controller->Persistencia:getServices(serviceType, date,numberOfPeople)

Usuario -> IU: reserveService()

IU->Controller: getUser()

alt 
IU->IU: logUser()

alt 
IU->IU: RegisterUser()

Controller->Controller: calculateCashAdvance()

Controller->Persistencia:createReserve(Reserve)

IU->IU:goToInfoReserve.




Controller->IU: EnviarSeña
Usuario->IU:PagarSeña
IU->Controller:EnviarPagoSeña
Controller-->GatewayPago: VerificarPagoSeña
GatewayPago->Controller: VerificaciónPago
Controller->Persistencia: RegistrarPagoSeña
Controller->Persistencia:ConfirmarReserva