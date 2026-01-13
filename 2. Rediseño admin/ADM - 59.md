## 1. Funcionalidad a Probar

**Registro de trámites CPT**

*Como usuario con un rol asignado*
*Quiero registrar los trámites asociados a un CPT o CPT legado*
*Para poder gestionarlos desde la PPE*

## 2. Datos de Prueba

Para la realización de las pruebas, se utilizaron los siguientes datos:

| N°  | Dato     | Nombre                                                                      |
| :-: | -------- | --------------------------------------------------------------------------- |
|  1  | Entidad  | Agencia de Gobierno Electrónico y Tecnologías de Información y Comunicación |
|  2  | Sistema  | agetic-client11                                                             |
|  3  | Rol      | TECNICO                                                                     |
|  4  | url      | https://v3-ppe-adm-cert.preprod.agetic.gob.bo/                              |
|  5  | ambiente | cert-preprod                                                                |
|  6  | Tramite  | Pago por certificación de antecedentes                                      |
|     |          |                                                                             |
## 3. Prueba Funcional - configuración exitoso

Verifica que el registro de tramites cumpla las reglas establecidas.

|  ID  | Tipo de Prueba | Caso de Prueba                                               | Entrada                                                                | Resultado Esperado                                                       | Estado |
| :--: | -------------- | ------------------------------------------------------------ | ---------------------------------------------------------------------- | ------------------------------------------------------------------------ | ------ |
| TC01 | Funcional      | Configurar un pago por CPT                                   | Todos los campos llenados correctamente                                | Registro exitoso, mensaje de confirmación, datos visibles en lista       | OK     |
| TC02 | Validacion     | Guardar con datos obligatorios en blanco                     | dejar campos en blanco                                                 | mensaje de validacion                                                    | OK     |
| TC03 | Funcional      | Visualizar configuracion                                     | tener todos los datos registrados                                      | ver los datos registrados en solo lectura                                | OK     |
| TC04 | Validacion     | editar datos registrados                                     | tener datos registrados                                                | Mensaje de validación, cuan el tramite tiene transacciones realizadas    | OK     |
| TC05 | Validación     | Valida que solo usuarios autorizados puedan realizar cambios | solo el rol tecnico puede realizar cambios o realizar la configuracion | casillas bloqueadas                                                      | OK     |
| TC06 | Funcional      | Ver credenciales de Autorización                             | El usuario presiona el botón "ver credenciales"                        | El sistema despliega una ventana modal con la credencia y valor ofuscado | OK     |
| TC07 | Funcional      | Enviar Credenciales de Autorización                          | El usuario presiona el boton "Enviar a mi correo"                      | El sistema despliega un mensaje que indica que el token fue enviado.     | OK     |
| TC08 | Funcional      | solicitar la baja al pago por QR                             | tener la configuracion aprobada                                        |                                                                          | OK     |
| TC09 | Funcional      | aprobar baja pago por QR                                     | tiene que tener una solicitud pendiente                                | Mensaje de validación y*** cambio de estado a BAJA REALIZADA***          | OK     |
| TC10 | Funcional      | Reactiva CPT que ha sido dado de baja                        | Dar de baja CPT                                                        | Mensaje de validación y cambio de estado a ACTIVO                        | OK     |

## 4. Evidencia de la Prueba: Validación de campos

<img src="Pasted image 20250729145054.png" width="550"/>

## 5. Evidencia: Llenado de campos

<img src="Pasted image 20250729145140.png" width="550"/>

## 6. Evidencia: Mensaje de tramite registrado

<img src="Pasted image 20250729145213.png" width="550"/>

## 7. Evidencia: Visualizar credenciales de trámite

<img src="Pasted image 20250729145312.png" width="550"/>
## 8. Evidencia: Envío de credencial por correo

<img src="Pasted image 20250729145353.png" width="550"/>

## 9. Evidencia TC10 Reactivacion de CPT
![[Pasted image 20250729095032.png]]

rol admin

![[Pasted image 20250804162545.png]]

rol tecnico

![[Pasted image 20250729095046.png]]