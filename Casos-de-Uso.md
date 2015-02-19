# Diagrama General de Casos de Uso 
![](https://raw.githubusercontent.com/AppDGOSE/appdgose-api/master/doc/Casos_de_Uso%20General.png)

## Casos de Uso Detallados
A continuación se presentara en detalle de cada uno de los casos de usos descritos en el 
diagrama de casos de uso general. Si deseas un versión más corta de los __Request__ y __Response__ revisa [Llamadas a la API](/AppDGOSE/appdgose-api/wiki/Llamadas-a-la-API)

### Caso de Uso: **Sign In**
##### Actores: Becario 
![](https://raw.githubusercontent.com/AppDGOSE/appdgose-api/master/doc/Sign_in.png)

##### Descripción 
El propósito del caso de uso Sign in, es el de proveer al Becario un lugar propicio y específico 
para ingresar a su cuenta de usuario y hacer uso de las herramientas que provee el sistema. 
##### Precondiciones
Estar registrado en el sistema de la DGOSE como becario y tener mínimo un día de antigüedad 
en dicho sistema, para que la sincronización entre ambos sistemas se lleve acabo con 
normalidad. 
##### Poscondiciones
El usuario contará con una sesión HTTP con la que el sistema lo identificara en sus solicitudes 
posteriores.

##### Flujo normal de eventos  
| Actor | Sistema |
|-------|---------|
| Se envía un ```GET``` para iniciar sesión con el JSON ```{"user":{"account_number":"123456789","password":"contraseña"}}``` a la dirección ```/users/sign_in/```  | El sistema verifica los datos, y regresa el siguiente JSON ```{"status": "200", "message":"Autentificación correcta","user": { "last_login":"2014-01-01 00:00:00 +0500" }}``` |
 
##### Flujo alternativo de eventos
| Actor | Sistema |
|-------|---------|
| Se envía un ```GET``` para iniciar sesión con el JSON ```{"user":{"account_number":"123456789","password":"contraseña"}}``` a la dirección ``/users/sign_in/``; los datos no existen en la DB | El sistema se da cuenta que no existe el _usuario_ y regresa el JSON ```{"status": "401", "message":"Credenciales inválidas"}``` |

##### Flujo excepcional de eventos
| Actor | Sistema |
|-------|---------|
| Se envía un ```GET``` para iniciar sesión con el JSON ```{"user":{"account_number":"123456789","password":"contraseña"}}``` a la dirección ``/users/sign_in/``; no se establece una conexión con la DB | El sistema falla al intentar comunicarse con la DB y regresa el JSON ```{"status": "500","message": "Internal Server Error"}``` |

### Caso de Uso: **Sign Out**
##### Actores: Becario 
![](https://raw.githubusercontent.com/AppDGOSE/appdgose-api/master/doc/Sign_out.png)

##### Descripción 
El propósito del caso de uso Sign out, es el de proveer al usuario un lugar propicio y específico 
para salir de su cuenta de Becario. 
##### Precondiciones 
Haber hecho uso del caso Sign in, y con esto, estar haciendo uso de las herramientas 
disponibles para el Becario entro del sistema. 
##### Poscondiciones 
Tener la garantía de haber salido satisfactoriamente del sistema y haber cerrado su sesión. 

##### Flujo normal de eventos
| Actor | Sistema |
|-------|---------|
| Se envía un ```DELETE``` con dirección ```/users/sign_out``` | El sistema regresa el JSON ```{"status": "200", "message":"Sesión cerrada"}``` |

##### Flujo alternativo de eventos
| Actor | Sistema |
|-------|---------|
| Se envía un ```DELETE``` con dirección ```/users/sign_out``` | El sistema no encuentra una sesión activa y regresa el JSON ```{"status": "200", "message": "No se pudo cerrar sesión"}``` |

##### Flujo excepcional de eventos
| Actor | Sistema |
|-------|---------|
| Se envía un ```DELETE``` con dirección ```/users/sign_out``` | El sistema no logra establecer una conexión con la DB y envía el JSON ```{"status": "500", "message": "Internal Server Error"}``` |

### Caso de Uso: **Query User Info**
##### Actores: Becario
![](https://raw.githubusercontent.com/AppDGOSE/appdgose-api/master/doc/Query%20User%20Info.png)

##### Descripción 
El propósito del caso de uso Query User Info es el de proveer al usuario un lugar propicio y 
específico para que el Becario pueda ver los datos que la DGOSE tiene registrados sobre él. 
##### Precondiciones 
Haber hecho uso del caso de uso Sign in, y con esto, estar haciendo uso de las herramientas 
disponibles para el Becario entro del sistema. 
##### Poscondiciones

##### Flujo normal de eventos
| Actor | Sistema |
|-------|---------|
| Se envía un ```GET``` a la dirección ```/profile/``` | El sistema regresa el JSON ```{"status": "200", "message": "profile found", "profile": {"student_number": "123456789", "name":"Jhon Doh", "email":{"unam":"user@unam.mx" ,"com":"user@example.com"}, "curp":"KLHFAS880621H00", "phone": {"direct": "1234567890", "mobile": "5512345678"},"school": "School name", "major": "Major","scholarship": {"name": "Lorem ipsum", "status":"Status"},"current_cycle": "2012-1"}, "bank": {"name": "Lorem ipsum", "account": "102938098a91212"}}``` |

##### Flujo alternativo de eventos
| Actor | Sistema |
|-------|---------|
| Se envía un ```GET``` a la dirección ```/profile/``` | El sistema no encuentra el perfil del becario y regresa el JSON ```{ "status": "404", "message": "No se encuentró el perfil"}``` |

##### Flujo excepcional de eventos
| Actor | Sistema |
|-------|---------|
| Se envía un ```GET``` a la dirección ```/profile/``` | El sistema no logra establecer una conexión con la DB y envía el JSON ```{"status": "500", "message": "Internal Server Error"}``` |

### Caso de Uso: **Query User Payment**
##### Actores: Becario 
![](https://raw.githubusercontent.com/AppDGOSE/appdgose-api/master/doc/Query_User_Payment.png)

##### Descripción
El propósito del caso de uso Query User Payment es el de proveer al usuario un lugar propicio y 
específico para que el Becario pueda ver el estado de los pagos del ciclo actual que la DGOSE 
tiene registrados. 
##### Precondiciones 
Haber hecho uso del caso de uso Sign in, y con esto, estar haciendo uso de las herramientas 
disponibles para el Becario entro del sistema.
##### Poscondiciones

##### Flujo normal de eventos
| Actor | Sistema |
|-------|---------|
| Se envía un ```GET``` a la dirección ```/payments/``` |  El sistema regresa el JSON ```{"status": "200", "message": "payments calendar", "payments": "bank": {"name": "Lorem ipsum", "account":" 1111222233334444"}, "calendar": [{"month": "Enero", "amount": "0", "done": "2 de febrero", "status": "Status"}, {"month":"Febrero", "amount": "0", "done":"1 de marzo", "status":"Status"}, ... , {"month": "Diciembre", "amount": "0", "done": "25 de diciembre", "status": "Status"}]}``` |

##### Flujo alternativo de eventos
| Actor | Sistema |
|-------|---------|
| Se envía un ```GET``` a la dirección ```/payments/``` | El sistema regresa el JSON ```{"status": "404", "message": "No se encuentraró el registro de los pagos"}``` |

##### Flujo excepcional de eventos
| Actor | Sistema |
|-------|---------|
| Se envía un ```GET``` a la dirección ```/payments/``` | El sistema no logra establecer una conexión con la DB y envía el JSON ```{"status": "500", "message": "Internal Server Error"}``` |

### Caso de Uso: **Query Events**
##### Actores: Becario 
![](https://raw.githubusercontent.com/AppDGOSE/appdgose-api/master/doc/Query_Events.png)

##### Descripción
El propósito del caso de uso Query Events es el de proveer al usuario un lugar propicio y 
específico para que el Becario pueda obtener los eventos más recientes que la DGOSE tiene 
registrados. 

##### Precondiciones
Haber hecho uso del caso de uso Sign in, y con esto, estar haciendo uso de las herramientas 
disponibles para el Becario entro del sistema. 

##### Poscondiciones

##### Flujo normal de eventos
| Actor | Sistema |
|-------|---------|
| Se envía un ```GET``` a la dirección ```/events/``` | El sistema regresa el JSON ```{"status":"200", "message":"events feed", "events": [{ "title":"lorem ipsum", "abstract":"lorem ipsum dolor sit amet...", "date":{"start":"", "end":"", "day" :"", "hour": ""}, "place":{"name":"name of the place", "location": ""}, "url":"", "alias" : "", "email":"event@server.com"}, ...]}``` |

##### Flujo alternativo de eventos
Este flujo no se puede dar en esta implementación.

##### Flujo excepcional de eventos
| Actor | Sistema |
|-------|---------|
| Se envía un ```GET``` a la dirección ```/events/``` | El sistema no logra establecer una conexión con la DB y envía el JSON ```{"status": "500", "message": "Internal Server Error"}``` |
