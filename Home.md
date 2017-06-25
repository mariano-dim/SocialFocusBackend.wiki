Welcome to the SocialFocusBackend wiki!

[API Tree](https://drive.google.com/file/d/0B0wm8odD-mBgSGJyMlFQcjlwSGM/view?usp=sharing)
![API Tree](http://i.imgur.com/6erIDLc.png)

Para conocer el estado de la aplicación springboot, se utiliza un Actuator, el mismo provee de algunos endpoint para consultar, por ejemplo:
 
 Salud de la aplicación: http://localhost:8080/health

Login:Acceder a algun recurso (el / no funciona tira 404)
1) entrar a algun recurso por ej: http://localhost:8080/connect/twitter
2) Si no encuentra cookie, nos manda al login http://localhost:8080/login
3) Loguearse con "user" y "password" (actualmente hardcodeado; en el proximo commit voy a integrar con mongodb)
4) Para probar la funcionalidad de la libreria spring social: http://localhost:8080/connect/twitter .
5) De ahi te va llevando.

{"status":"UP","diskSpace":{"status":"UP","total":732865490944,"free":206635798528,"threshold":10485760},"mongo":{"status":"UP","version":"3.2.4"}}

Ejemplo 1
Crea un usuario en la colección de usuarios

 curl -i -X POST -H "Content-Type:application/json" -d'{"email":"mariano.dim@gmail.com",  "clave":"user123" , "telefono":"1515151515", "fechaNacimiento":"1980-01-01", "pais":"Argentina", "provincia":"Buenos Aires", "ciudad":"Don Torcuato", "calle":"Guayaquil 1111"}' http://localhost:8080/api/usuario

######Ejemplo 2
Busca los datos del usuario con el email pasado como parametro

 ```
curl http://localhost:8080/api/usuario/email/mariano.dim@gmail.com

```

Ejemplo 3
Busca los datos del usuario con el ID pasado como parámetro

 curl http://localhost:8080/api/usuario/id/57cb81b0ad1550a201f74594

Ejemplo 4
Para obtener Todos los Usuarios

 curl http://localhost:8080/api/usuario/

Servicio de Tokens

Grabar un Token
curl -i -X POST -H "Content-Type:application/json" -d'{"id":"1","email":"emii.corsaro@gmail.com","socialnetwork":"Twitter","token":"asdadasdasd","secret":"aksdaskdnasdasdsad"}' http://localhost:8080/api/usuario/push

Obtener un Token de una Red Social especifica
http://localhost:8080/api/usuario/token/twitter/email/emii.corsaro@gmail.com?socialnetwork=Twitter

Esto retornará el token asociado a la red social Twitter para el usuario mencionado.
{"id":"1","creationDate":1475957906609,"modDate":1475957907134,"email":"emii.corsaro@gmail.com","socialnetwork":"Twitter","token":"asdadasdasd","secret":"aksdaskdnasdasdsad"}

Servicios de Twitter

Obtener Timeline de un usuario que vinculó su red social Twitter a Social Focus
http://localhost:8080/api/tweets/email/emii.corsaro@gmail.com

Obtener Timeline de un "amigo" del usuario que vinculó su red social Twitter a Social Focus
http://localhost:8080/api/tweets/UserTimeline/<Usuario amigo>?email=emii.corsaro@gmail.com

Estos mismos ejemplos se pueden realizar con Postman o similar


Modificar una clave pasando como parametro un email y la nueva clave
--------------------------------------------------------------------
Ejemplo
--------
1) Primero se debe levantar el FakeEmail

cd fakeemail
<br>
java -jar fakeSMTP-2.0.jar -o . -p 2525


2) Para ejecutar el servicio que envia email con token/link al usuario
<br>

curl -i -X POST -H "Content-Type:application/json" http://localhost:8080/api/usuario//token/email/mariano.dim@gmail.com
<br>

Este servicio retorna un JSON, como el siguiente:
<br>

{"id":"594f76ed4146213cb622c0fb","tokenEmail":"mariano.dim@gmail.com","token":"f624baca-2bef-4798-a4ba-ca2bef079878","tokenEnabled":true,"tokenExpiration":1498466413762}

3) Para ejecutar el servicio de cambio de clave
Se debe indicar un token valido, que es retornado por el servicio anterior

curl -i -X PATCH -H "Content-Type:application/json" -d'{"email":"mariano.dim@gmail.com", "clave":"user123"}' 
http://localhost:8080/api/usuario/email/mariano.dim@gmail.com/token/0b1a4f7a-4b02-4bbf-9a4f-7a4b02dbbf41
<br>
Si el token no es valido:
<br>
-->   Porque no existe en la BD
<br>
-->   Porque expiro, por defecto cuando se genera el token, la fecha de expiracion es HOY mas un dia
<br>

Retorna una exception InvalidTokenException

<br>

Si el token corresponde con el usuario y es valido
Cambia la clave del usuario y envia un email avisandole al mismo que se ha cambiado la clave
<br>

Este servicio retorna un JSON como el siguiente:
<br>

{"id":"57f054c599ff9597a3885f72","email":"mariano.dim@gmail.com","clave":"user123","creationDate":1475368133444,"telefono":"1515151515","fechaNacimiento":315532800000,"pais":"Argentina","provincia":"Buenos Aires","ciudad":"Don Torcuato","calle":"Guayaquil 1111"}


Caso de uso implementado para recuperar la clave del usuario SocialFocus
------------------------------------------------------------------------

1) User clicks the forgot password link.
2) In the forgot password page, system prompts the user to enter the email address he/she has registered in to the system.
3) An email which contains a link to reset the password is sent to the given email address in step above.
4) User clicks the link and he/she get redirected to a page(reset password) where user can enter his new password.
5) In Reset Password page, the field "email address" is filled automatically and it cannot be changed.
6) Then user enter his new password and the field related to the email address in the database is updated.



