## 1. Funcionalidad a Probar

**Monitorear Pruebas de Certificación**

*COMO usuario del Sistema con rol TÉCNICO*
*QUIERO realizar el monitoreo al avance de las pruebas de certificación realizadas*
*PARA poder concluir la etapa de pruebas*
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

Verifica que el monitoreo de pruebas de certificación sea exitoso.

| ID  | Tipo de Prueba | Caso de Prueba                                                                                 | Entrada                                                                             | Resultado Esperado                                                                                                               | Estado |
| :-: | :------------: | ---------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | :----: |
|  1  |   Funcional    | La interfaz de pruebas y certificación, muestra los diferentes documentos sectores habilitados | documentos sectores habilitados                                                     | Solo muestra los documentos sectores habilitados en la configuración de pruebas                                                  |   OK   |
|  2  |   Funcional    | La interfaz muestra contempla la fecha de inicio junto con la hora real                        | Fecha de inicio de prueba                                                           | Filtra las operaciones , contemplando la fecha y hora de inicio de prueba                                                        |   OK   |
|  3  |   Validación   | Rango de fecha de inicio de pruebas                                                            | Registro de una fechas antes de la fecha de inicio y posterior a la fecha actual    | El sistema valida y no permite el registro en dicho rango                                                                        |   OK   |
|  4  |   Funcional    | Facturas generadas                                                                             | Se selecciona el icono "ver facturas generadas"                                     | El sistema muestra una ventana modal con información: documento sector, nro. transacción, numero factura, fecha de emisión y cuf |   OK   |
|  5  |   Funcional    | Resumen de pruebas                                                                             | Se vizualiza el cuadro resumen de las pruebas                                       | El sistema despliega el cuadro resumen de pruebas acorde al formato establecido                                                  |   OK   |
|  6  |   Funcional    | Cuadro estadístico                                                                             | Se vizualiza el cuadro de emisiones realizadas acorde a la configuración de pruebas | El Sistema despliega el gráfico estadístico con las pruebas realizadas para todos los tipos de emisiones establecidas            |   OK   |
|  7  |   Funcional    | Reinicio de Pruebas                                                                            | Reinicio de Pruebas en el estado PRUEBA_CERTIFICACION                               | Se reinician las pruebas en la etapa de pruebas y certificación                                                                  |   OK   |
|  8  |   Funcional    | Concluir pruebas de certificación                                                              | Completar las pruebas asignadas                                                     | El sistema muestra las opciones de "Certificar" y "Rechazar"                                                                     |   OK   |

## 4. Evidencia: Monitore de pruebas de certificación

<img src="Pasted image 20250723104804.png" width="550"/>

## 5. Evidencia: Conclusión de pruebas de certificación

<img src="Pasted image 20250723104844.png" width="550"/>
