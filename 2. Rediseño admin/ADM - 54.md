## 1. Funcionalidad a Probar

**Gestión de cuentas bancarias**

*Como ADMINISTRADOR*
*Quiero visualizar la modalidad de pago por CPT - legado*
*Para poder asignar esta modalidad de pago a un sistema cliente*

## 2. Datos de Prueba

Para la realización de las pruebas, se utilizaron los siguientes datos:

| N°  | Campo           | Valor                                                                       |     |
| :-: | --------------- | --------------------------------------------------------------------------- | --- |
|  1  | Entidad         | Agencia de Gobierno Electrónico y Tecnologías de Información y Comunicación |     |
|  2  | Sistema Cliente | agetic-client01                                                             |     |
|  3  | Rol             | Administrador                                                               |     |
|  4  | url             | https://v3-ppe-adm-cert.preprod.agetic.gob.bo/adm/login                     |     |
|  5  | ambiente        | cert- preprod                                                               |     |
## 3. Prueba Funcional - Registro exitoso

Asignar una modalidad de pago a un sistema cliente
### Datos de Entrada:

## Casos de Prueba



|  ID  | Tipo de Prueba | Caso de Prueba                            | Entrada                                       | Resultado Esperado                                                                                                                           | Estado |     |
| :--: | -------------- | ----------------------------------------- | --------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | ------ | --- |
| TC01 | Funcional      | Registro exitoso de una modalidad de pago | elegir una modalidad de pago                  | Registro exitoso, mensaje de confirmación.                                                                                                   | OK     |     |
| TC02 | Funcional      | Edición de modalidad de pago              | tener una modalidad de pago seleccionada      | Registro exitoso, mensaje de confirmación.                                                                                                   | OK     |     |
| TC03 | seguridad      | Edición de modalidad de pago no permitida | tener una modalidad de pago seleccionada      | Mensaje de error                                                                                                                             | OK     |     |
| TC04 | Reglas         | Modalidad de Pago  CPT - legado           | tener elegido la modalidad de pago CPT legado | no se debe mostrar la seccion Respuesta en esta modalidad                                                                                    | OK     |     |
| TC05 | Funcional      | Visualizar la modalidad de pago           | tener una modalidad de pago ya seleccionada   | visualiza en la sección “Modalidad de prestación de servicios” la modalidad<br>seleccionada con los medios de pago o facturación habilitados | OK     |     |
| TC06 | Funcional      | solicitar la baja del pago por CPT        | tener el pago CPT aprovado                    | Mensaje de validación y cambio de estado a ACTIVO                                                                                            | OK     |     |
|      |                |                                           |                                               |                                                                                                                                              |        |     |
## Evidencia de la Prueba

### TC01 -  Captura de pantalla guardar modalidad de pago

![[Pasted image 20250725103615.png]]

TC02 - Edición de modalidad de pago

![[Pasted image 20250725103749.png]]

TC03 - Edición de modalidad de pago no permitida

![[Pasted image 20250725103641.png]]

TC04 - Modalidad de Pago  CPT - legado

![[Pasted image 20250725103823.png]]

TC05 - Visualizar la modalidad de pago

![[Pasted image 20250725111821.png]]