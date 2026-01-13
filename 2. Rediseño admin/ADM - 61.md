## 1. Funcionalidad a Probar

**Configuración de pago por Tarjeta de Crédito/débito**

*Como TÉCNICO*
*Quiero configurar el método de pago por Tarjeta de Crédito / débito
*Para poder utilizarlo en mi aplicación*

## 2. Datos de Prueba

Para la realización de las pruebas, se utilizaron los siguientes datos:


| N°  | Dato     | Nombre                                                                      |
| :-: | -------- | --------------------------------------------------------------------------- |
|  1  | Entidad  | Agencia de Gobierno Electrónico y Tecnologías de Información y Comunicación |
|  2  | Sistema  | agetic-cliente08                                                            |
|  3  | Rol      | Tecnico                                                                     |
|  4  | url      | https://v3-ppe-adm-cert.preprod.agetic.gob.bo/                              |
|  5  | ambiente | cert-preprod                                                                |
|     |          |                                                                             |
## 3. Prueba Funcional - configuración exitoso

Gestión de respuestas

|  ID  | Tipo de Prueba | Caso de Prueba                                               | Entrada                                                                | Resultado Esperado                                                 | Estado |     |
| :--: | -------------- | ------------------------------------------------------------ | ---------------------------------------------------------------------- | ------------------------------------------------------------------ | ------ | --- |
| TC01 | Funcional      | configurar un pago por Tarjeta de Crédito / debito           | Todos los campos llenados correctamente                                | Registro exitoso, mensaje de confirmación, datos visibles en lista | OK     |     |
| TC02 | Validacion     | guardar con datos obligatorios en blanco                     | dejar campos en blanco                                                 | mensaje de validación                                              | OK     |     |
| TC03 | Funcional      | visualizar configuración                                     | tener todos los datos registrados                                      | ver los datos registrados ofuscados                                | OK     |     |
| TC04 | Funcional      | editar datos registrados                                     | tener datos registrados                                                | Mensaje de validacion                                              | OK     |     |
| TC05 | Seguridad      | Valida que solo usuarios autorizados puedan realizar cambios | solo el rol tecnico puede realizar cambios o realizar la configuracion | casillas bloqueadas                                                | OK     |     |
| TC06 | Funcional      | dar de baja pago por tarjeta de credito                      | tener aprobada la configuracion                                        | Mensaje de validación y*** cambio de estado a BAJA REALIZADA***    | OK     |     |
|      |                |                                                              |                                                                        |                                                                    |        |     |

## Evidencia de la Prueba


TC01 - configurar un pago por Tarjeta de Crédito / debito

![[Pasted image 20250729144852.png]]

TC02 - guardar con datos obligatorios en blanco

![[Pasted image 20250725132215.png]]

TC03 - visualizar configuración

![[Pasted image 20250725132134.png]]


TC04 - editar datos registrados

![[Pasted image 20250725131918.png]]

TC06 - probar baja Tarjeta de Crédito / débito

![[Pasted image 20250805085647.png]]

