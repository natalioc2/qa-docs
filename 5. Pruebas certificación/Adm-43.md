## 1. Funcionalidad a Probar

**Confirmar la conclusión de Pruebas Iniciales**

*COMO usuario del Sistema con rol TÉCNICO*
*QUIERO confirmar la conclusión de la etapa de pruebas iniciales*
*PARA poder solicitar la etapa de certificación*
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

Verifica que la configuración de la cantidad de pruebas sea exitoso.

| ID  | Tipo de Prueba | Caso de Prueba                                    | Entrada                                                           | Resultado Esperado                                                                                                                      | Estado |
| :-: | :------------: | ------------------------------------------------- | ----------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | :----: |
|  1  |   Funcional    | Pruebas no completadas                            | Se concluye las pruebas y se presiona el botón "concluir pruebas" | El sistema muestra una ventana modal donde se muestra el detalle de las pruebas no completadas y no se permite continuar con el proceso |   OK   |
|  2  |   Validación   | Ejecutar pruebas con usuario diferente de TECNICO | Se quiere concluir pruebas iniciales con rol diferente de TECNICO | El sistema oculta el botón "Concluir Pruebas" y no deja realizar la acción correspondiente                                              |   OK   |
|  3  |   Funcional    | Confirmación de pruebas completadas               | Se concluye las pruebas y se presiona el botón "concluir pruebas" | El sistema despliega una ventana modal, donde se solicita la habilitación de pruebas de certificación.                                  |   OK   |
|  4  |   Funcional    | Cambio de estado a SOLICITUD_PRUEBA               | Se habilita las pruebas                                           | El sistema cambia el estado de aprobación a SOLICITUD_PRUEBA                                                                            |   OK   |
|  5  |   Validación   | Emisiones de facturas                             | El usuario con rol TECNICO, realiza emisiones de facturas         | El servicio de emisión de facturas no permite la operación cuando el registro se encuentra en estado SOLICITUD_PRUEBA                   |   OK   |

## 4. Evidencia: Monitoreo de pruebas

<img src="Pasted image 20250722162643.png" width="550"/>


## 5. Evidencia: Observaciones encontradas en la etapa de pruebas

<img src="Pasted image 20250722162716.png" width="550"/>


## 6. Evidencia: Pruebas completadas acorde a configuración

<img src="Pasted image 20250722162807.png" width="550"/>


## 7. Evidencia: Validación de emisión de facturas

<img src="Pasted image 20250722162845.png" width="550"/>

