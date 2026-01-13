## 1. Funcionalidad a Probar

**Validar enlaces de notificación de pago y facturación**

*COMO Usuario con rol Administrador*
*QUIERO validar los enlaces de notificación de pagos y facturación de un sistema cliente*
*PARA poder verificar el estado actual del servicio*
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

Verifica que la validación de los enlaces de notificación sea exitoso.

| ID  | Tipo de Prueba | Caso de Prueba                                   | Entrada                                                            | Resultado Esperado                                                                                               | Estado |
| :-: | :------------: | ------------------------------------------------ | ------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------- | :----: |
|  1  |   Funcional    | Validación manual de  URL de notificación        | Enlace de notificación valida                                      | Se despliega el resultado de servicio disponible                                                                 |   OK   |
|  2  |   Funcional    | Validación manual de  URL de notificación        | Enlace de notificación no valido                                   | El sistema despliega el error cuando el enlace no es vṕalido.                                                    |   OK   |
|  3  |   Funcional    | Envío de correo - resultado de la verificación   | Verificación del enlace de notificación                            | El sistema despliega una ventana modal donde se envía la respuesta de la verificación y un mensaje personalizado |   OK   |
|  4  |   Funcional    | Aprobación de la modalidad de pago o facturación | Aprobación de una modalidad de pago cuando no existe observaciones | El sistema aprueba la solicitud y el método de pago y se encuentra disponible para operar                        |   OK   |
|  5  |   Funcional    | Aprobación de la modalidad de pago o facturación | Aprobación de una modalidad de pago cuando existe observaciones    | El sistema despliega un error cuando el método de pago contempla algún error por alguna configuración faltante   |   OK   |

## 4. Evidencia:  Validación de notificación

<img src="Pasted image 20250723133134.png" width="550"/>

## 5. Evidencia: Validación de la notificación por el ADMINISTRADOR

<img src="Pasted image 20250723133223.png" width="550"/>

## 6. Evidencia: Envio de correo resultado de la validación

<img src="Pasted image 20250723133256.png" width="550"/>
