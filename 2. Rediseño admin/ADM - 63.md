# 1. Funcionalidad a Probar

**Gestión de sucursales y punto de venta**

*Como TÉCNICO*
*Quiero registrar la sucursales y puntos de venta
*Para poder emitir facturas electrónicas con dichas sucursales*

## 2. Datos de Prueba

Para la realización de las pruebas, se utilizaron los siguientes datos:


| N°  | Dato     | Nombre                                                                      |
| :-: | -------- | --------------------------------------------------------------------------- |
|  1  | Entidad  | Agencia de Gobierno Electrónico y Tecnologías de Información y Comunicación |
|  2  | Sistema  | Agetic-client02                                                             |
|  3  | Rol      | Tecnico                                                                     |
|  4  | url      | https://v3-ppe-adm-cert.preprod.agetic.gob.bo/                              |
|  5  | ambiente | Cert-preprod                                                                |
|     |          |                                                                             |
## 3. Prueba Funcional - configuración exitoso

Gestión de respuestas

|  ID  | Tipo de Prueba | Caso de Prueba                                                                  | Entrada                                                                | Resultado Esperado                                | Estado |
| :--: | -------------- | ------------------------------------------------------------------------------- | ---------------------------------------------------------------------- | ------------------------------------------------- | ------ |
| TC01 | Funcional      | Abrir formulario de registro de sucursal                                        | tener Facturación electrónica en línea aprobada                        | visualizar formulario para registro de sucursales | OK     |
| TC02 | Validacion     | guardar con datos obligatorios en blanco                                        | dejar campos en blanco                                                 | mensaje de validación                             | OK     |
| TC03 | Integracion    | validar datos con el SIAT                                                       | llenar datos con informacion correcta                                  | muestra mensaje de validación                     | P      |
| TC04 | Funcional      | dar de baja una surcursal (inactivar)                                           | tener una sucursal activa                                              | mensaje de validacion                             | OK     |
| TC05 | Funcional      | Editar una sucursal                                                             | tener una sucursal registrada                                          | mensaje de validacion                             | OK     |
| TC06 | Funcional      | Registrar un punto de venta                                                     | Tener una sucusal ya registrada                                        | mensaje de validacion                             | OK     |
| TC07 | Validacion     | guardar formulario con datos obligatorios vacios                                | dejar campos en blanco                                                 | mensaje de validacion                             | OK     |
| TC08 | Funcional      | inactivar un punto de venta                                                     | tener un punto de venta registrado correctamente                       | mensaje de validacion                             | OK     |
| TC09 | Funcional      | editar punto de venta                                                           | tener un punto de venta registrado                                     | mensaje de validacion                             | OK     |
| TC10 | Funcional      | visualizar configuración sucursal                                               | tener todos los datos registrados                                      | ver los datos registrados                         | OK     |
| TC11 | Funcional      | visualizar configuración punto de venta                                         | tener todos los datos registrados                                      | ver los datos registrados                         | OK     |
| TC12 | Funcional      | configurar documento fiscal                                                     | tener la configuración de facturación electrónica aprobada             | mensaje de validacion                             | OK     |
| TC13 | Funcional      | visualizar los productos SIN                                                    | tener la configuración de facturación electrónica aprobada             | abrir lista de productos                          | OK     |
| TC14 | Funcional      | decargar productos SIN                                                          | tener activo la accion descargar CSV                                   | descargar el archivo en formato CSV               | OK     |
| TC15 | Funcional      | Habilitar simulación de emisión de documentos por contingencia                  | tener Facturación electrónica en línea aprobada                        | mensaje de validacion                             | OK     |
| TC16 | Funcional      | Habilitar simulación de emisión de documentos de ajuste                         | tener Facturación electrónica en línea aprobada                        | mensaje de validacion                             | OK     |
| TC17 | Seguridad      | Valida que solo usuarios autorizados puedan realizar cambios (solo rol técnico) | solo el rol técnico puede realizar cambios o realizar la configuración | casillas bloqueadas                               | OK     |
|      |                |                                                                                 |                                                                        |                                                   |        |

## Evidencia de la Prueba

### Captura de pantalla configuración exitosa

TC01 - Abrir formulario de registro de sucursal

![[Pasted image 20250728125116.png]]
****

TC02 - guardar con datos obligatorios en blanco

![[Pasted image 20250728125233.png]]

TC03 - validar datos con el SIAT

![[Pasted image 20250728125837.png]]
crear sucursal

![[Pasted image 20250730101140.png]]


TC06- Registrar un punto de venta

![[Pasted image 20250728131239.png]]

TC07 - guardar formulario con datos obligatorios vacíos

![[Pasted image 20250728131348.png]]

TC08 - inactivar un punto de venta

![[Pasted image 20250728131513.png]]

![[Pasted image 20250805092351.png]]



TC10 - visualizar configuración sucursal

![[Pasted image 20250728132306.png]]

TC10 - visualizar configuración punto de venta

![[Pasted image 20250728132046.png]]

TC12 - configurar documento fiscal

![[Pasted image 20250728132523.png]]

TC13 - visualizar los productos SIN

![[Pasted image 20250728132703.png]]

TC14 - decargar productos SIN

![[Pasted image 20250728132808.png]]

TC15 - Habilitar simulación de emisión de documentos por contingencia

![[Pasted image 20250728132913.png]]

TC16  - Habilitar simulación de emisión de documentos de ajuste

![[Pasted image 20250728132950.png]]