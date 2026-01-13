# 1. Funcionalidad a Probar

**Filtrar información de pago**

*Como USUARIO con un rol asignado*
*Quiero filtrar los registros de los pagos de un sistema
*Para poder visualizar la información*

## 2. Datos de Prueba

Para la realización de las pruebas, se utilizaron los siguientes datos:

| N°  | Dato     | Nombre                                                                      |
| :-: | -------- | --------------------------------------------------------------------------- |
|  1  | Entidad  | Agencia de Gobierno Electrónico y Tecnologías de Información y Comunicación |
|  2  | Sistema  | agetic-client02                                                             |
|  3  | Rol      | Administrador / Técnico / soporte                                           |
|  4  | url      | https://v3-ppe-adm-cert.preprod.agetic.gob.bo/adm/login                     |
|  5  | ambiente | cert- preprod                                                               |
|     |          |                                                                             |
## 3. Prueba Funcional - Autorizar solicitud

Visualizar el registro de pagos:

|  ID  | Tipo de Prueba | Caso de Prueba | Entrada                                      | Resultado Esperado                                            | Estado |                                                     |
| :--: | -------------- | -------------- | -------------------------------------------- | ------------------------------------------------------------- | ------ | --------------------------------------------------- |
| TC01 | Funcional      | filtrar pagos  | se debe tener por lo menos 1 pago registrado | que el sistema muestre el pago seleccionado de forma ordenada | X      | la opcion filtro estado de notificacion no coincide |
|      |                |                |                                              |                                                               |        |                                                     |
|      |                |                |                                              |                                                               |        |                                                     |

## Evidencia de la Prueba

### Captura de pantalla filtrar pagos

![[Pasted image 20250708133624.png]]