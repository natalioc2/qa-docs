# 1. Funcionalidad a Probar

**Visualizar el registro de los pagos**

*Como USUARIO con un rol asignado*
*Quiero visualizar el registro de los pagos de un sistema cliente
*Para poder verificar un pago especifico*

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

|  ID  | Tipo de Prueba | Caso de Prueba      | Entrada                                      | Resultado Esperado                                            | Estado |     |
| :--: | -------------- | ------------------- | -------------------------------------------- | ------------------------------------------------------------- | ------ | --- |
| TC01 | Funcional      | Visualizar registro | se debe tener por lo menos 1 pago registrado | que el sistema muestre el pago seleccionado de forma correcta | OK     |     |
|      |                |                     |                                              |                                                               |        |     |

## Evidencia de la Prueba

### Captura de pantalla visualizar pagos

![[Pasted image 20250708132309.png]]


![[Pasted image 20250708132109.png]]