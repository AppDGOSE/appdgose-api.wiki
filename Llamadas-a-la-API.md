# API

Todos los campos `message` son para ser mostrados al usuario.

## Inicio de sesión.
### Request
- URL: `/users/sign_in/`
- Method: `POST`
- Content-Type: `application/json`

```json
    {
        "user": {
            "account_number":"123456789",
            "password":"$1!sdfuig8sdvgj9sadcvrf442"
        }
    }
```

### Response
- Content-Type: `application/json`

```json
    {
        "status": "200",
        "message":"Autentificación correcta",
        "user": {
            "last_login":"2014-01-01 00:00:00 +0500"
            "new_events": false/true
        }
    }
```

- Respuesta en caso de algún error:

```json
{
    "status": "401",
    "message":"Credenciales inválidas"
}
```

## Cerrar sesión
### Request
- URL: `/users/sign_out/`
- Method: `DELETE`

### Response
- Content-Type: `application/json`

```json
{
    "status": "200",
    "message":"Sesión cerrada"
}
```

- Respuesta en caso de algún error:

```json
{
	"status": "200",
	"message": "No se pudo cerrar sesión"
}
```

## Perfil del becario
### Request
- URL: `/profile/`
- Method: `GET`

### Response exitoso
- Content-Type: `application/json`

```json
{
    "status": "200",
    "message":"profile found",
    "profile": {
        "student_number":"123456789",
        "name":"Jhon Doh",
        "email":{
            "unam":"user@unam.mx",
            "com":"user@example.com"
        },
        "curp":"KLHFAS880621H00",
        "phone":{
            "direct":"1234567890",
            "mobile":"5512345678"
        },
        "school":"School name",
        "major":"Major",
        "scholarship":{
            "name":"Lorem ipsum",
            "status":"Status"
        },
        "current_cycle":"2012-1"
    }
}
```

### Response fallido

```json
{
	"status": "404",
    "message": "No se encontró el perfil"
}
```

## Calendario de pagos
### Request
- URL: `/payments/`
- Method: `GET`

### Response
- Content-Type: `application/json`

```json
{
    "status": "200",
    "message":"payments calendar",
    "payments":
        "bank":{
            "name":"Lorem ipsum",
            "account":"1111222233334444"
        },
        "calendar":[
            {"month":"Enero", "amount": "0", "done":"2 de febrero", "status":"Status"},
            {"month":"Febrero", "amount": "0", "done":"1 de marzo", "status":"Status"},
            ...
            {"month":"Diciembre", "amount": "0", "done":"25 de diciembre", "status":"Status"}
        ]
}
```

### Response fallido

```json
{
	"status": "404",
    "message": "No se encontró el registro de los pagos"
}
```

## Eventos
## Request
- URL: `/events/`
- Method: `GET`

### Response
- Content-Type: `application/json`

```json
{
    "status":"200",
    "message":"events feed",
    "events": [
        {
            "title":"lorem ipsum",
            "abstract":"lorem ipsum dolor sit amet...",
            "date":{
                "start":"",
                "end":""
            },
            "place":{
                "name":"name of the place",
                "location": ""
            },
            "url":"",
			"alias" : "",
            "email":"event@server.com"
        },
        ...
    ]
}
```

## Request
- URL: `/events/seen`
- Method: `POST`

### Response
- Content-Type: `application/json`

```json
{
    "status":"200",
    "message":"events updated"
}
```

## DB no disponible
### Response
- Content-type: `application/json`

```json
{
	"status": "500",
	"message": "Internal Server Error"
}
```
