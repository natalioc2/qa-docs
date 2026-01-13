## 1. Funcionalidad a Probar

**Gestión de respuestas (notificaciones al sistema cliente)**

*Como USUARIO*
*Quiero registrar y editar las respuestas (notificaciones al sistema cliente)
*Para poder utilizarlas en el registro de tramite*

## 2. Datos de Prueba

Para la realización de las pruebas, se utilizaron los siguientes datos:


| N°  | Dato     | Nombre                                                                      |
| :-: | -------- | --------------------------------------------------------------------------- |
|  1  | Entidad  | Agencia de Gobierno Electrónico y Tecnologías de Información y Comunicación |
|  2  | Sistema  | agetic-client02                                                             |
|  3  | Rol      | Administrador / Técnico / soporte                                           |
|  4  | url      | https://v3-ppe-adm-cert.preprod.agetic.gob.bo/                              |
|  5  | ambiente | Cert - preprpd                                                              |
|     |          |                                                                             |
## 3. Prueba Funcional - Registro exitoso

Verifica que las Notificaciones / respuestas del pago se guarden correctamente

### Datos de Entrada:

|  ID  | Tipo de Prueba | Caso de Prueba                                                        | Entrada                                                                      | Resultado Esperado                                                           | Estado |
| :--: | -------------- | --------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ------ |
| TC01 | Funcional      | Registro exitoso  de guardado de notificaciones / respuestas de pago  | Todos los campos llenos Correctamente                                        | Registro exitoso, mensaje de confirmación, datos visibles en lista           | OK     |
| TC02 | Seguridad      | Actualizacion de registros                                            | Solo con Rol técnico, Actualizar campos ya registrados con anterioridad      | Registro exitoso, mensaje de confirmación, datos visibles en lista           | OK     |
| TC03 | Integracion    | Verificar URL y obtener respuesta (servicio Verificado Correctamente) | campos llenados correctamente y presionar Verificar URL                      | Mensaje Servicio disponible y cambio de estado a servicio disponible         | OK     |
| TC04 | integracion    | Verificar URL y obtener respuesta (servicio no verificado)            | campos llenados correctamente y presionar Verificar URL                      | Mensaje Servicio No disponible y cambio de estado a servicio No disponible   | OK     |
| TC05 | validacion     | Guardar datos sin llenar datos obligatorios                           | dejar en blanco una o mas casillas obligatorias                              | Mensaje: dato obligatorio                                                    | OK     |
| TC06 | Seguridad      | Enviar correo (URL Notificacion)                                      | rol Administrador :Url de notificacion llenado correctamente y verificar Url | ver formulario para envio de correo con la respuesta generada por el sistema | OK     |
|      |                |                                                                       |                                                                              |                                                                              |        |
## Evidencia de la Prueba

TC01- Captura de pantalla Registro exitoso

![[Pasted image 20250729142458.png]]

## Evidencia de la Prueba
TC02 - Captura de pantalla Actualizar Respuestas

![[Pasted image 20250729142608.png]]

## Evidencia de la Prueba

TC03 - Captura de pantalla Verificar URL

![[Pasted image 20250729142202.png]]

## Evidencia de la Prueba

TC05 - Captura de pantalla Dato Faltante

![[Pasted image 20250729142639.png]]

## Evidencia de la Prueba

TC06- Captura de pantalla Envio de correo

![[Pasted image 20250729142234.png]]
