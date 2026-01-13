## 1. Funcionalidad a Probar

**Configuración de pago por código QR**

*Como USUARIO*
*Quiero configurar el método de pago por código QR 
*Para poder utilizarlo en mi aplicación*

## 2. Datos de Prueba

Para la realización de las pruebas, se utilizaron los siguientes datos:


| N°  | Dato     | Nombre                                                                      |
| :-: | -------- | --------------------------------------------------------------------------- |
|  1  | Entidad  | Agencia de Gobierno Electrónico y Tecnologías de Información y Comunicación |
|  2  | Sistema  | agetic-client04                                                             |
|  3  | Rol      | Tecnico                                                                     |
|  4  | url      | https://v3-ppe-adm-cert.preprod.agetic.gob.bo/                              |
|  5  | ambiente | cert-preprod                                                                |
|     |          |                                                                             |
## 3. Prueba Funcional - configuración exitoso

Gestión de respuestas

|  ID  | Tipo de Prueba | Caso de Prueba                                               | Entrada                                                                | Resultado Esperado                                                 | Estado |
| :--: | -------------- | ------------------------------------------------------------ | ---------------------------------------------------------------------- | ------------------------------------------------------------------ | ------ |
| TC01 | Funcional      | configurar un pago por codigo QR                             | Todos los campos llenados correctamente                                | Registro exitoso, mensaje de confirmación, datos visibles en lista | OK     |
| TC02 | Validacion     | guardar con datos obligatorios en blanco                     | dejar campos en blanco                                                 | mensaje de validacion                                              | OK     |
| TC03 | Funcional      | visualizar configuracion                                     | tener todos los datos registrados                                      | ver los datos registrados ofuscados                                | OK     |
| TC04 | Funcional      | editar datos registrados                                     | tener datos registrados                                                | Mensaje de validacion                                              | OK     |
| TC05 | Seguridad      | Valida que solo usuarios autorizados puedan realizar cambios | solo el rol tecnico puede realizar cambios o realizar la configuracion | casillas bloqueadas                                                | OK     |
| TC06 | Funcional      | solicitar la baja al pago por QR                             | tener la configuracion aprobada                                        | Mensaje de validacion y cambio de estado                           | OK     |
| TC07 | Funcional      | aprobar baja pago por QR                                     | tiene que tener una solicitud pendiente                                | Mensaje de validación y*** cambio de estado a BAJA REALIZADA***    | OK     |
|      |                |                                                              |                                                                        |                                                                    |        |

## Evidencia de la Prueba

TC01 -  Captura de pantalla configuración exitosa

![[Pasted image 20250708092404.png]]

TC02 - datos en blanco

![[Pasted image 20250708092557.png]]

TC03- visualizar configuracion

![[Pasted image 20250729144736.png]]

TC04- editar datos registrados

![[Pasted image 20250708092713.png]]

TC06- solicitar la baja al pago por QR

aprobar solicitud de baja QR

![[Pasted image 20250729111608.png]]

TC07

![[Pasted image 20250805085254.png]]

![[Pasted image 20250805085307.png]]




