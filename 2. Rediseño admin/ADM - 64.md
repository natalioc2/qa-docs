## 1. Funcionalidad a Probar

**Autorizar solicitud de aprobación**

*Como USUARIO con un rol asignado*
*Quiero solicitar la aprobación de un método de pago*
*Para poder acceder a la PPE y/o SEFE*

## 2. Datos de Prueba

Para la realización de las pruebas, se utilizaron los siguientes datos:

| N°  | Dato     | Nombre                                                                      |
| :-: | -------- | --------------------------------------------------------------------------- |
|  1  | Entidad  | Agencia de Gobierno Electrónico y Tecnologías de Información y Comunicación |
|  2  | Sistema  | agetic-client11                                                             |
|  3  | Rol      | Administrador / Tecnico                                                     |
|  4  | url      | https://v3-ppe-adm-cert.preprod.agetic.gob.bo                               |
|  5  | ambiente | Cert-preprod                                                                |
|     |          |                                                                             |
## 3. Prueba Funcional - Autorizar solicitud

Verifica que se pueda enviar y aprobar la solicitud correctamente:

## Casos de Prueba

|  ID  | Tipo de Prueba | Rol           | Caso de Prueba                                                          | Entrada                                                 | Resultado Esperado                                                                           | Estado |     |
| :--: | -------------- | ------------- | ----------------------------------------------------------------------- | ------------------------------------------------------- | -------------------------------------------------------------------------------------------- | ------ | --- |
| TC01 | Funcional      | Tecnico       | Enviar solicitud de aprobación para metodo CPT                          | llenar todos los datos correctamente y presionar enviar | Mensaje de validación y cambio de estado                                                     | OK     |     |
| TC02 | Funcional      | Administrador | aprobar solicitud de cpt                                                | tiene que tener una solicitud pendiente                 | Mensaje de validación y cambio de estado a APROBADO                                          | OK     |     |
| TC03 | Funcional      | Administrador | rechazar solicitud de cpt                                               | tiene que tener una solicitud pendiente                 | Mensaje de validación y cambio de estado a RECHAZADO                                         | OK     |     |
| TC04 | Funcional      | Tecnico       | solicitar baja CPT                                                      | metodo de pago CPT aprobado                             | Mensaje de confirmación de solicitud de baja enviada                                         | OK     |     |
| TC05 | Funcional      | Administrador | Aprobar Baja CPT                                                        | tiene que tener una solicitud pendiente                 | Mensaje de validación y cambio de estado a BAJA REALIZADA                                    | OK     |     |
| TC07 | Validacion     | Tecnico       | grabar formulario con datos obligatorios en blanco CPT                  | Campos vacíos                                           | mensaje de validacion                                                                        | OK     |     |
|      |                |               |                                                                         |                                                         |                                                                                              |        |     |
| TC08 | Funcional      | Tecnico       | Enviar solicitud de aprobación para método Tarjeta de Crédito / débito  | llenar todos los datos correctamente y presionar enviar | Mensaje de validación y cambio de estado                                                     | OK     |     |
| TC09 | Funcional      | Administrador | aprobar solicitud de Tarjeta de Credito/debito                          | tiene que tener una solicitud pendiente                 | Mensaje de validación y cambio de estado a APROBADO                                          | OK     |     |
| TC10 | Funcional      | Arministrador | rechazar solicitud Tarjeta de Crédito / débito                          | tiene que tener una solicitud pendiente                 | Mensaje de validación y cambio de estado a RECHAZADO                                         | OK     |     |
| TC11 | Funcional      | Tecnico       | solicitar baja Tarjeta de Crédito / débito                              | metodo de pago aprobado                                 | Mensaje de confirmación de solicitud de baja enviada                                         | OK     |     |
| TC12 | Funcional      | Administrador | aprobar baja Tarjeta de Crédito / débito                                | tiene que tener una solicitud pendiente                 | Mensaje de validación                                                                        | OK     |     |
| TC13 | Validacion     | Tecnico       | grabar formulario con datos obligatorios en blanco Tarjeta              | Campos vacíos                                           | el formulario se grava pero solo se puede enviar la solicitud si el formulario esta completo | OK     |     |
| TC14 | Funcional      | Administrador | Reactivar un método  (Tarjeta de Crédito / débito) que fue dado de baja | el método tiene que estar dado de baja                  | Mensaje de validación y cambio de estado a ACTIVO                                            | OK     |     |
|      |                |               |                                                                         |                                                         |                                                                                              |        |     |
| TC15 | Funcional      | Tecnico       | Enviar solicitud de aprobación para método QR                           | llenar todos los datos correctamente y presionar enviar | Mensaje de validación y cambio de estado                                                     | OK     |     |
| TC16 | Funcional      | Administrador | aprobar solicitud de Pago por QR                                        | tiene que tener una solicitud pendiente                 | Mensaje de validación y cambio de estado a APROBADO                                          | OK     |     |
| TC17 | Funcional      | Administrador | rechazar solicitud Pago por QR                                          | tiene que tener una solicitud pendiente                 | Mensaje de validación y cambio de estado a RECHAZADO                                         | OK     |     |
| TC18 | Funcional      | Tecnico       | solicitar baja pago por QR                                              | metodo de pago aprobado                                 | Mensaje de confirmación de solicitud de baja enviada                                         | OK     |     |
| TC19 | Funcional      | Administrador | aprobar baja pago por QR                                                | tiene que tener una solicitud pendiente                 | Mensaje de validación y*** cambio de estado a BAJA REALIZADA***                              | OK     |     |
| TC20 | Validacion     | Tecnico       | grabar formulario con datos obligatorios en blanco QR                   | Campos vacíos                                           | El botón de enviar solicitud solo se debe activar cuando el formulario este completo         | OK     |     |
| TC21 | Funcional      | Administrador | Reactivar un método QR que fue dado de baja                             | el método tiene que estar dado de baja                  | Mensaje de validación y cambio de estado a ACTIVO                                            | OK     |     |
|      |                |               |                                                                         |                                                         |                                                                                              |        |     |
|      |                |               |                                                                         |                                                         |                                                                                              |        |     |

TC01- Enviar solicitud de aprobación para método CPT

![[Pasted image 20250728151047.png]]

![[Pasted image 20250728151130.png]]

![[Pasted image 20250728152905.png]]

TC02 - aprobar solicitud de cpt

![[Pasted image 20250728153119.png]]

![[Pasted image 20250728153148.png]]


TC03 - echazar solicitud de cpt

![[Pasted image 20250728152947.png]]

![[Pasted image 20250728153006.png]]

![[Pasted image 20250728153050.png]]

TC04 - Solicitar baja de metodo de pago CPT

![[Pasted image 20250728153446.png]]
![[Pasted image 20250728153538.png]]

TC05 - aprobar baja de pago por CPT

![[Pasted image 20250728153640.png]]
![[Pasted image 20250728153657.png]]![[Pasted image 20250728153806.png]]

TC07 - grabar formulario con datos obligatorios en blanco (CPT)

![[Pasted image 20250730082116.png]]

Al momento de enviar solicitud el sistema te muestra que los campos obligatorios 
![[Pasted image 20250729113022.png]]

TC08- Enviar solicitud de aprobación para método Tarjeta de Crédito / débito

![[Pasted image 20250729100005.png]]

![[Pasted image 20250729100428.png]]

TC09 -  aprobar solicitud de Tarjeta de Credito/debito

![[Pasted image 20250729100642.png]]

TC10 - rechazar solicitud Tarjeta de Crédito / débito

![[Pasted image 20250729100513.png]]
![[Pasted image 20250729100555.png]]

TC11 - Solicitud de baja Tarjeta Credito/Debito

![[Pasted image 20250729101028.png]]

![[Pasted image 20250729101042.png]]

TC12 - probar baja Tarjeta de Crédito / débito

![[Pasted image 20250729101157.png]]

![[Pasted image 20250729101217.png]]

No cambio de estado a BAJA REALIZADA
![[Pasted image 20250729101348.png]]

TC13 - grabar formulario con datos obligatorios en blanco (Tarjeta Credito/Debito)

![[Pasted image 20250729095853.png]]

Al momento de enviar solicitud el sistema te muestra que los campos obligatorios 
![[Pasted image 20250729100031.png]]
![[Pasted image 20250729100130.png]]

TC14 - Reactivar un método que fue dado de baja

![[Pasted image 20250729102648.png]]

TC15 - Enviar solicitud de aprobación para método QR

![[Pasted image 20250729110916.png]]

![[Pasted image 20250729110929.png]]

TC16 - aprobar solicitud de Pago por QR

![[Pasted image 20250729111327.png]]
![[Pasted image 20250729111337.png]]

TC17 - Rechazar solicitud de pago QR

![[Pasted image 20250729111229.png]]
![[Pasted image 20250729111245.png]]

TC18 - solicitar baja pago por QR

![[Pasted image 20250729111456.png]]

![[Pasted image 20250729111526.png]]

TC19 - aprobar solicitud de baja QR

![[Pasted image 20250729111608.png]]

![[Pasted image 20250729111627.png]]


TC20 - grabar formulario con datos obligatorios en blanco QR

![[Pasted image 20250729110417.png]]

![[Pasted image 20250729110724.png]]

TC21 - Reactivar un método que fue dado de baja

![[Pasted image 20250729111807.png]]

![[Pasted image 20250729111839.png]]