# Diagrama General de Casos de Uso 
![](https://raw.githubusercontent.com/AppDGOSE/appdgose-api/master/doc/Casos_de_Uso%20General.png)

## Casos de Uso Detallados
A continuación se presentara el detalle de cada uno de los casos de usos descritos en el 
diagram de casos de uso general. El formato de los __Request__ y __Response__ se explican a detalle en [Llamadas a la API](/AppDGOSE/appdgose-api/wiki/Llamadas-a-la-API)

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
| Se envía un _request_ para iniciar sesión, con datos correctos | El sistema verifica los datos, y regresa un JSON como respuesta, de ahora en adelante el usuario estará identificado en la API via HTTP |
 
##### Flujo alternativo de eventos
| Actor | Sistema |
|-------|---------|
| Se envía un _request_ para iniciar sesión, los datos no existen en la DB | El sistema se da cuenta que no existe el _usuario_ y regresa un JSON con el formato correspondiente |

##### Flujo excepcional de eventos
| Actor | Sistema |
|-------|---------|
| Se envía un _request_ para iniciar sesión | El sistema falla al intentar comunicarse con la DB y regresa el JSON correspondiente junto con el status HTTP correspondiente |