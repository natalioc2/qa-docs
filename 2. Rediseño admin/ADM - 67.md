## 1. Funcionalidad a Probar

**Autenticación con ciudadanía digital**

*Como USUARIO con un rol asignado*
*Quiero que los usuarios asignados sean ciudadanos digitales*
*Para poder mejorar la seguridad del acceso al sistema*

## 2. Datos de Prueba

Para la realización de las pruebas, se utilizaron los siguientes datos:

| N°  | Dato     | Nombre                                                                      |
| :-: | -------- | --------------------------------------------------------------------------- |
|  1  | Entidad  | Agencia de Gobierno Electrónico y Tecnologías de Información y Comunicación |
|  2  | Sistema  |                                                                             |
|  3  | Rol      | Administrador / Técnico / soporte / Certificador                            |
|  4  | url      | https://v3-ppe-adm.preprod.agetic.gob.bo/adm/login                          |
|  5  | ambiente | cert - preprod                                                              |
|     |          |                                                                             |
## 3. Prueba Funcional - Autorizar solicitud

Autenticarse con ciudadanía digital :

## Casos de Prueba

|  ID  | Tipo de Prueba | Caso de Prueba                             | Entrada                                                    | Resultado Esperado                              | Estado |
| :--: | -------------- | ------------------------------------------ | ---------------------------------------------------------- | ----------------------------------------------- | ------ |
| TC01 | Funcional      | Ingresar al sistema con ciudadania digital | Estar registrado en ciudadania digital                     | ingresar al sistema con el rol correspomndiente | OK     |
| TC02 | Funcional      | colocar credenciales incorrectas           | colocar datos incorrectos para ingresar                    | Mensaje de validacion                           | OK     |
| TC03 | Funcional      | Negar ingreso sin ciudadania digital       | el usuario no cuenta con un registro en ciudadania digital | Mensaje de validación                           | OK     |
| TC04 | Seguridad      | usuario sin rol asignado                   | ingresa con su ciudadania digital                          | Mensaje de validacion                           | OK     |


## Evidencia de la Prueba

TC01- ingreso con ciudadanía digital

![[Pasted image 20250708112601.png]]

## Evidencia de la Prueba

TC02 - error en datos de ingreso 

![[Pasted image 20250708112649.png]]

## Evidencia de la Prueba

TC03- usuario sin rol asignado

![[Pasted image 20250708112924.png]]