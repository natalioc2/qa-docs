# 1. Funcionalidad a Probar

**Configuración para facturación electrónica**

*Como TÉCNICO*
*Quiero configurar los datos necesarios para facturación electrónica*
*Para poder utilizarlo en mi aplicación*

## 2. Datos de Prueba

Para la realización de las pruebas, se utilizaron los siguientes datos:


| N°  | Dato     | Nombre                                                                      |
| :-: | -------- | --------------------------------------------------------------------------- |
|  1  | Entidad  | Agencia de Gobierno Electrónico y Tecnologías de Información y Comunicación |
|  2  | Sistema  | fndr-client02                                                               |
|  3  | Rol      | Tecnico                                                                     |
|  4  | url      | https://v3-ppe-adm-cert.preprod.agetic.gob.bo/                              |
|  5  | ambiente | Cert-preprod                                                                |
|     |          |                                                                             |
|     |          |                                                                             |
## 3. Prueba Funcional - configuración exitoso

Gestión de respuestas

|  ID  | Tipo de Prueba | Caso de Prueba                                               | Entrada                                                                | Resultado Esperado                                                 | Estado |
| :--: | -------------- | ------------------------------------------------------------ | ---------------------------------------------------------------------- | ------------------------------------------------------------------ | ------ |
| TC01 | Funcional      | configurar facturacion electronica                           | Todos los campos llenados correctamente                                | Registro exitoso, mensaje de confirmación, datos visibles en lista | OK     |
| TC02 | Validar        | guardar con datos obligatorios en blanco                     | dejar campos en blanco                                                 | mensaje de validación                                              | OK     |
| TC03 | Funcional      | visualizar configuración                                     | tener todos los datos registrados                                      | ver los datos registrados ofuscados                                | OK     |
| TC04 | Funcional      | editar datos registrados                                     | tener datos registrados                                                | Mensaje de validacion                                              | OK     |
| TC05 | Seguridad      | Valida que solo usuarios autorizados puedan realizar cambios | solo el rol técnico puede realizar cambios o realizar la configuración | casillas bloqueadas                                                | OK     |
| TC06 | Funcional      | solicitar baja                                               | tener la configuracion aprobada                                        |                                                                    |        |
|      |                |                                                              |                                                                        |                                                                    |        |
|      |                |                                                              |                                                                        |                                                                    |        |

## Evidencia de la Prueba

### Captura de pantalla configuración exitosa

TC01 - configurar un pago por Tarjeta de Crédito / debito

![[Pasted image 20250728094448.png]]

TC02 - guardar con datos obligatorios en blanco

![[Pasted image 20250728095131.png]]

TC03 - visualizar configuración

![[Pasted image 20250728094955.png]]

TC04 - editar datos registrados

![[Pasted image 20250728094817.png]]