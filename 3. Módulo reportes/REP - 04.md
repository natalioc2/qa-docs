## 1. Funcionalidad a Probar

**Descargar reporte**

*Como USUARIO con un rol asignado*
*Quiero filtrar información
*Para poder descargar la misma en formato CSV*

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
## 3. Prueba Funcional - Descargar reporte

Visualizar el registro de pagos:

|  ID  | Tipo de Prueba | Caso de Prueba             | Entrada                                                             | Resultado Esperado                                                                      | Estado |     |
| :--: | -------------- | -------------------------- | ------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | ------ | --- |
| TC01 | Funcional      | descargar reporte          | se debe tener por lo menos 1 pago registrado y precionar descargar  | que el sistema muestre el pago seleccionado de forma ordenada y descarga el formato CSV | OK     |     |
| TC02 | Funcional      | descargar reporte filtrado | seleccionar el filtrado que deseamos imprimir y presionar descargar | el sistema muestre los pago filtrados de forma ordenada y descarga el formato CSV       | X      |     |
|      |                |                            |                                                                     |                                                                                         |        |     |

## Evidencia de la Prueba

### Captura de pantalla descargar reporte en formato CSV

![[Pasted image 20250708141601.png]]

![[Pasted image 20250708141705.png]]
## Evidencia de la Prueba

### Captura de pantalla descargar reporte filtrado en formato CSV

![[Pasted image 20250708141705.png]]

![[Pasted image 20250709101427.png]]