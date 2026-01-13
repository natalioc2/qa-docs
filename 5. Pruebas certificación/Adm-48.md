## 1. Funcionalidad a Probar

**Transferir certificación al ambiente de producción**

*COMO Usuario con rol Administrador o Certificador*
*QUIERO transferir la configuración de la certificación en el ambiente de Producción*
*PARA habilitar las emisiones con la nueva configuración en el sistema cliente.*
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

Verifica que la transferencia de la configuración al componente de producción sea exitoso.

| ID  | Tipo de Prueba | Caso de Prueba                               | Entrada                                                                 | Resultado Esperado                                                                                          | Estado |
| :-: | :------------: | -------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | :----: |
|  1  |   Funcional    | Seleccionar estado de aprobación CERTIFICADO | Se cuenta con un certificado generado en el componente de Certificación | El sistema muestra el certificado para descarga y la opción de aprobación de configuración.                 |   OK   |
|  2  |   Funcional    | Aprobación de Configuración                  | Se elige la opción "Configuración pendiente de aprobación"              | El Sistema despliega una ventana modal con el detalle de certificación del sistema                          |   OK   |
|  3  |   Funcional    | Cambio de estado de aprobación               | Aprobación de la configuración                                          | El estado de aprobación cambia a APROBADO.                                                                  |   OK   |
|  4  |   Funcional    | Configuración de documentos sectores         | Aprobación de configuración realizada                                   | El sistema muestra la configuración de la certificación aprobada y se encuentra lista para emitir facturas. |   OK   |


## 4. Evidencia:  Certificación completada

<img src="Pasted image 20250723125040.png" width="550"/>

## 5. Evidencia: Aprobación y firma de documento

<img src="Pasted image 20250723125122.png" width="550"/>

## 6. Evidencia: Estado de aprobación - CERTIFICADO

<img src="Pasted image 20250723125218.png" width="550"/>

## 7. Evidencia: Certificación de Cliente  -  componente de producción

<img src="Pasted image 20250723125315.png" width="550"/>

## 8. Evidencia: Certificación vigente

<img src="Pasted image 20250723125353.png" width="550"/>

## 9. Evidencia: Estado de Aprobación - componente de producción

<img src="Pasted image 20250723125431.png" width="550"/>

## 10. Evidencia: Aprobación de la configuración

<img src="Pasted image 20250723125506.png" width="550"/>
