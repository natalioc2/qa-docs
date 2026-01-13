## 1. Funcionalidad a Probar

**Adicion de filtros en el reporte de pagos**

*Como USUARIO con un rol asignado*
*Quiero visualizar el filtro por identificador de pago*
*Para poder buscar un pago especifico*

## 2. Datos de Prueba

Para la realización de las pruebas, se utilizaron los siguientes datos:

| N°  | Dato     | Nombre                                                                      |
| :-: | -------- | --------------------------------------------------------------------------- |
|  1  | Entidad  | Agencia de Gobierno Electrónico y Tecnologías de Información y Comunicación |
|  2  | Sistema  | agetic-client02                                                             |
|  3  | Rol      | Administrador / Técnico / soporte                                           |
|  4  | url      | https://v3-ppe-adm.preprod.agetic.gob.bo/adm/login                          |
|  5  | ambiente | V3 - Pre Producion                                                          |
|     |          |                                                                             |
## 3. Prueba Funcional - Autorizar solicitud

Verificar que se visualicen todos los filtros para la opción pagos :

## Casos de Prueba

|  ID  | Tipo de Prueba | Caso de Prueba                                        | Entrada                       | Resultado Esperado                                      | Estado |
| :--: | -------------- | ----------------------------------------------------- | ----------------------------- | ------------------------------------------------------- | ------ |
| TC01 | Funcional      | visualizar los filtros de búsqueda en la opción pagos | presionar la opción busqueda  | visualizar todas las opciones de busqueda correctamente | OK     |
| TC02 | funcional      | visualizar la casilla identificador de pago           | seleccionar un metodo de pago | visualizar la casilla identificador de pago             | OK     |
| TC03 | Funcional      | filtrar pago                                          | buscar solo pagos por CPT     | visualizar solo pagos CPT                               | OK     |


## Evidencia de la Prueba

TC01 - visualización de filtros

![[Pasted image 20250729150556.png]]

## Evidencia de la Prueba

TC02-  visualización casilla identificador de pago

![[Pasted image 20250729150628.png]]

## Evidencia de la Prueba

TC03-  filtar pagos

![[Pasted image 20250729150704.png]]