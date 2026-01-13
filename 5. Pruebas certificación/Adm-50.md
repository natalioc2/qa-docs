## 1. Funcionalidad a Probar

**Asignar tipo de rol SOPORTE y CERTIFICADOR**

*COMO Usuario con rol Administrador*
*QUIERO asignar los tipos roles de SOPORTE y/o CERTIFICADOR a un Usuario*
*PARA acceder a los módulos de Pruebas y Certificación.*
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

Verifica que la asignación del rol SOPORTE Y CERTIFICADOR sea exitoso.

| ID  | Tipo de Prueba | Caso de Prueba                        | Entrada                                     | Resultado Esperado                                                             | Estado |
| :-: | :------------: | ------------------------------------- | ------------------------------------------- | ------------------------------------------------------------------------------ | :----: |
|  1  |   Funcional    | Adición de rol a un nuevo usuario     | Se crea un nuevo usuario y se asigna un rol | El sistema asigna el rol SOPORTE, CERTIFICADOR o ADMINISTRADOR correctamente.  |   OK   |
|  2  |   Funcional    | Modificación de un rol existente      | Se actualiza un rol previo definico         | El sistema asigna el rol SOPORTE, CERTIFICADOR o ADMINISTRADOR correctamente.  |   OK   |
|  3  |   Funcional    | Dar de baja el rol tipo ADMINISTRADOR | Se da de baja un rol de tipo ADMINISTRADOR  | Al dar de baja el rol, el sistema asigna otro rol no ADMINISTRADOR al usuario. |   OK   |


## 4. Evidencia:  Asignar un rol de tipo Administrador

<img src="Pasted image 20250723134641.png" width="550"/>

## 5. Evidencia: Eliminar un rol de tipo Administrador

<img src="Pasted image 20250723134718.png" width="550"/>
