## 1. Funcionalidad a Probar

**Registrar respaldo de certificación por excepción**

*COMO usuario del Sistema con rol CERTIFICADOR*
*QUIERO realizar el registro del respaldo respectivo*
*PARA poder concluir con la etapa de certificación por excepción*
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

Verifica que el registro del respaldo por excepción sea exitoso.

| ID  | Tipo de Prueba | Caso de Prueba                               | Entrada                                          | Resultado Esperado                                                              | Estado |
| :-: | :------------: | -------------------------------------------- | ------------------------------------------------ | ------------------------------------------------------------------------------- | :----: |
|  1  |   Funcional    | Registro de respaldo                         | certificación aprobado por excepción             | El sistema despliega  una ventana modal donde se carga el documento de respaldo |   OK   |
|  2  |   Funcional    | Validar firma de documento                   | Se agrega un documento de respaldo por excepción | El sistema despliega las firmas registradas en el documento de respaldo         |   OK   |
|  3  |   Funcional    | Firmar y Aprobar                             | El documento es firmado y aprobado               | Una vez firmado correctamente, registro cambia al estado CERTIFICADO            |   OK   |
|  4  |   Funcional    | Envio de correo electrónico de certificación | El registro es aprobado                          | El sistema envía un correo para notificar la certificación reciente.            |   OK   |



## 4. Evidencia:  Certificación vigente - registro de respaldo

<img src="Pasted image 20250723153710.png" width="550"/>
## 5. Evidencia: Respaldo de Certificación

<img src="Pasted image 20250723153738.png" width="550"/>

## 6. Evidencia: Firma y aprobación

<img src="Pasted image 20250723153813.png" width="550"/>

## 7. Evidencia: Notificación de la certificación

<img src="Pasted image 20250723153847.png" width="550"/>
