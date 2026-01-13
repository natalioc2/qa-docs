## 1. Funcionalidad a Probar

**Reiniciar  pruebas de integración**

*COMO usuario con rol Técnico*
*QUIERO modificar la configuración de los tipos de documentos fiscales habilitados para el sistema cliente en el ambiente de CERTIFICACIÓN*
*PARA poder re-iniciar nuevamente el proceso de pruebas de integración con el SEFE*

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

Verifica que el reinicio de las pruebas cumpla las reglas establecidas.

| ID  | Tipo de Prueba | Caso de Prueba                                                     | Entrada                                                | Resultado Esperado                                                          | Estado |
| :-: | :------------: | ------------------------------------------------------------------ | ------------------------------------------------------ | --------------------------------------------------------------------------- | :----: |
|  1  |   Funcional    | Interruptor que habilita o deshabilita las emisiones seleccionadas | El interruptor o switch se encuentra encendido         | Se habilota solamente las emsiones individuales y de contingencia           |   OK   |
|  2  |   Funcional    | Interruptor que habilita o deshabilita las emisiones seleccionadas | El interruptor o switch se encuentra apagado           | Se deshabilita todas las emisiones selecionadas del documento sector.       |   OK   |
|  3  |   Validación   | Reinicio de cantidades de pruebas                                  | Reiniciar pruebas iniciales                            | Las cantidades de pruebas  por cada tipo de documento se establecen a cero. |   OK   |
|  4  |   Validación   | El rol TECNICO esta habilitado para realizar el renicio de pruebas | Se reinicia las pruebas con un rol diferente a TECNICO | El sistema no permite la modificación de los documentos sectores            |   OK   |


## 4. Evidencia de la habilitación y des-habilitacion de documentos sectores

<img src="Pasted image 20250722140429.png" width="550"/>

## 5. Evidencia de actualización de rol diferente de TECNICO

<img src="Pasted image 20250722140530.png" width="550"/>
