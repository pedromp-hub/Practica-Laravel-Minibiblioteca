# DOCUMENTACIÓN PRÁCTICA MINI BIBLIOTECA<br>

/*---------------------------- Proyecto y entorno -------------------------*/

1º Crear un nuevo proyecto llamado Biblioteca.<br>
![alt text](img/{0B225B1F-91BC-437D-BB16-8D151BAFD591}.png)

2º Crear la base de datos biblioteca y un usuario con todos los privilegios:<br>
- Creación BD:
![alt text](img/{C55B8025-C30D-4DC0-9868-E4614DD90D84}.png)

- Creación de usuario: (Contraseña: biblioteca)
![alt text](img/{5A32C26A-4A3E-4B34-9694-5262D2B5239A}.png)
![alt text](img/{92413A41-83F1-44F1-BFDE-6CB42F8AA2D4}.png)

- Configuración del archivo .env: <br>
![alt text](img/{EEF08501-1D72-4138-94E0-C5EF899BE028}.png)

3º En .env poner APP_LOCALE=es y APP_FALLBACK_LOCALE=es: <br>
![alt text](img/{7596AAD1-9345-4198-AB2A-C5D84602F613}.png)

4º Instalar laravel/ui y generar la autenticación con Bootstrap: <br>
![alt text](img/{FE031B42-4A09-487D-90B0-659AC31A312D}.png)
![alt text](img/{B8E2082E-089B-401E-98ED-4B8968A7AA45}.png)

5º Corregir los permisos (chown / chmod) y comprueba que ves la página en el navegador (La página de Laravel): <br>
![alt text](img/{F38034EF-50A5-47A0-9C68-28A5807EED93}.png)
![alt text](img/{9B207C9F-AADD-4DD9-9C0B-CADF7A92DF8B}.png)

(Tenemos que crear una migración para que funcione)
![alt text](img/{E571D42A-F653-4C98-892C-BF32E11634BA}.png)
![alt text](img/{83534CB0-53D4-49A3-9006-EEF85EF3B4ED}.png)


/*---------------------------- Usuarios -------------------------*/