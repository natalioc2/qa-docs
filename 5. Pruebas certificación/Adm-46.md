## 1. Funcionalidad a Probar

**Aprobar o rechazar Pruebas de Certificación*

*COMO usuario con rol CERTIFICADOR*
*QUIERO aprobar o rechazar las pruebas de certificación*
*PARA poder continuar con la siguiente etapa de habilitación del sistema cliente en ambiente de Producción.*
## 2. Datos de Prueba

| N°  | Dato       | Nombre                                                                      |
| :-: | ---------- | --------------------------------------------------------------------------- |
|  1  | Entidad    | Agencia de Gobierno Electrónico y Tecnologías de Información y Comunicación |
|  2  | Sistema    | agetic-client02                                                             |
|  3  | Rol        | Administrador                                                               |
|  4  | Componente | CERT-PREPROD                                                                |
|  5  | Ambiente   | http://v3-ppe-adm-cert.preprod.agetic.gob.bo                                |
|  6  | Método     | Facturación                                                                 |
## 3. Prueba Funcional

Verifica que la aprobación o el rechazo sea exitoso.

| ID  | Tipo de Prueba | Caso de Prueba                                                            | Entrada                                                                     | Resultado Esperado                                                                                              | Estado |
| :-: | :------------: | ------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | :----: |
|  1  |   Funcional    | Rechazar pruebas de certificación por que no cumple las pruebas asignadas | Pruebas de certificación asignadas realizadas                               | El sistema permite registrar el detalle delmotivo de rechazo                                                    |   OK   |
|  2  |   Funcional    | Rechazo  y reinicio de pruebas                                            | Pruebas de certificacion rechazadas                                         | El sistema cambia a el estado CREADO, se reinician las pruebas de certificación y se notifica por correo        |   OK   |
|  3  |   Funcional    | Aprobar pruebas de certificación                                          | Pruebas de certificación asignadas realizadas                               | El sistema despliega una ventana modal con la certificación del cliente.                                        |   OK   |
|  4  |   Funcional    | Aprobar y Firmar certificación                                            | Se presiona aprobar y firmar certificado                                    | El sistema despliega el firmador AGETIC y procede con la firma del documento, el estado se cambia a CERTIFICADO |   OK   |
|  5  |   Funcional    | Error al firmar el documento                                              | Al proceder con la firma, la misma es invalida o las credenciales expiraron | El sistema despliega el error y no procede con la firma                                                         |   OK   |
|  6  |   Funcional    | Visualización del Certificado, con el usuario con rol CERTIFICADOR        | El usuario con rol CERTIFICADOR ingresa al modulo de pruebas                | El sistema muestra el certificado correspondiente y el estado de pruebas                                        |   OK   |
|  7  |   Funcional    | Aprobación por excepcion                                                  | Se procede a la aprobación por excepción previa justificación               | El sistema despliega una ventana modal para el registro de la aprobación por excepción.                         |   OK   |


## 4. Evidencia:  Certificación por excepción

<img src="Pasted image 20250723151259.png" width="550"/>




