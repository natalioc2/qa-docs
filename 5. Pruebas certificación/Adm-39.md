## 1. Funcionalidad a Probar

**Habilitar los tipos de documento fiscales por flujo de emisión**

*COMO Usuario con rol TÉCNICO*
*QUIERO habilitar los tipos de documentos fiscales*
*PARA utilizar el sistema cliente en el SEFE (ambiente CERTIFICACIÓN)*

## 2. Datos de Prueba

| N°  | Dato       | Nombre                                                                      |
| :-: | ---------- | --------------------------------------------------------------------------- |
|  1  | Entidad    | Agencia de Gobierno Electrónico y Tecnologías de Información y Comunicación |
|  2  | Sistema    | agetic-client02                                                             |
|  3  | Rol        | Administrador / Técnico / soporte                                           |
|  4  | Componente | CERT-PREPROD                                                                |
|  5  | Ambiente   | http://v3-ppe-adm-cert.preprod.agetic.gob.bo                                |
|  6  | Método     | Facturación                                                                 |
## 3. Prueba Funcional

Verifica que la habilitación de documentos fiscales sea exitoso, según las reglas establecidas.

| ID  | Tipo de Prueba | Caso de Prueba                                                   | Entrada                                                                                  | Resultado Esperado                                                                    | Estado |
| :-: | :------------: | ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | :----: |
|  1  |   Funcional    | Habilitación exitosa de un documento sector                      | Emisión Individual                                                                       | Habilitación de una emisión individual                                                |   OK   |
|  2  |   Funcional    | Habilitación de emisión múltiple, masiva y cafc.                 | Seleccionar emisión múltiple, masiva o cafc                                              | Habilitación de emisiónes opcionales, siempre que exista una emisión seleccionada.    |   OK   |
|  3  |   Validación   | Habilitación conjunta de emisión individual y contingencia       | Habilitación emisión individual                                                          | Emisión individual y contingencia, selección automática conjunta                      |   OK   |
|  4  |   Validación   | Habilitación, Anulación y Reversión                              | habilitación de anulación y reversión, siempre y cuando se seleccione un tipo de emisión | habilitación de anulación y reversión.                                                |   OK   |
|  5  |   Validación   | Habilitación conjunta de anulación y reversión                   | Habilitación anulación                                                                   | anulación y reversión, selección automática conjunta                                  |   OK   |
|  6  |   Validación   | Validaciones adicionales                                         | Habilitar el documento sector 24. nota de credito fiscal                                 | Siempre y cuando al menos 1, 11, 17, 23  de los documentos sectores este seleccionado |   OK   |
|  7  |   Validación   | Validaciones adicionales                                         | Habilitar el documento sector 29. nota de de conciliación                                | Siempre y cuando este seleccionado el documento 13 factura de sevicios básicos        |   OK   |
|  8  |   Funcional    | Mostrar cuadro de dialogo cuando se preciona guardar             | precionar el boton guardar, despues de seleccionar una emisión                           | Mostrar cuadro de dialogo, que muestra el inicio de pruebas.                          |   OK   |
|  9  |   Funcional    | Cambiar estado de registro a CREADO                              | Cambio de estado al crear el registro                                                    | Cambio de estado de aplicación a CREADO                                               |   OK   |
| 10  |   Funcional    | Las cantidades se pruebas se inizializan en cero                 | Inicializar pruebas                                                                      | Cantidades se inicializan en cero                                                     |   OK   |

## Evidencia de la habilitación de documentos sectores

<img src="Pasted image 20250722134103.png" width="550"/>


## Evidencia Cambio de estado

<img src="Pasted image 20250722134151.png" width="550"/>

## Evidencia cuadro de dialogo de reinicio de pruebas

<img src="Pasted image 20250722134313.png" width="550"/>

