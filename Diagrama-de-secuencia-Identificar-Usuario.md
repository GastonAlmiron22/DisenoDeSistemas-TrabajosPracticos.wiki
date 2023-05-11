title Identificar Usuario

Usuario->UI:emal

UI->Controller:getUser(email)

Controller->Repositorio:getUser(email)

alt
Controller-->UI: errorMessage
UI->UI: goToRegister()
else
Controller-->UI: successMessage


Usuario->UI:password

UI->Controller:validatePassword(password)

Controller->Repositorio:getPassword(email)

Controller ->Controller: validatePassword(email,password)

alt
Controller-->UI: errorMessage
else
Controller-->UI: successMessage
UI->UI: goToHome(user)

