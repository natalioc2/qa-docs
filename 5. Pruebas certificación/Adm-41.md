## 1. Funcionalidad a Probar

**Configurar la cantidad de pruebas por tipo de emisión**

*COMO Usuario con rol Administrador*
*QUIERO Configurar la cantidad de pruebas necesarias por tipo de emisión*
*PARA Poder cumplir con la cantidad de pruebas requeridas por etapa*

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

| ID  | Tipo de Prueba | Caso de Prueba                          | Entrada                                                                         | Resultado Esperado                                                             | Estado |
| :-: | :------------: | --------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ | :----: |
|  1  |   Funcional    | Configurar cantidad de pruebas          | El usuario administrador selecciona configuración de pruebas                    | El sistema muestra la interfaz de cantidades de pruebas para su configuración. |   OK   |
|  2  |   Validación   | Numero configurado mayor a cero         | Se registra un valor no mayor a cero                                            | El sistema valida y exige que el mismo sea mayor a cero                        |   OK   |
|  3  |   Validación   | Cantidad máxima  de pruebas igual a 500 | Se registra una cantidad mayor a 500 pruebas                                    | El Sistema valida que la cantidad registrada sea mayor a 500 pruebas           |   OK   |
|  4  |   Funcional    | Total de pruebas configuradas           | El total de pruebas es tomado en cuenta en el modulo de pruebas y certificación | Las cantidades se muestran en el módulo de pruebas y certificación             |   OK   |

## 4. Evidencia: configuración de cantidades de pruebas

<img src="Pasted image 20250722144311.png" width="550"/>

## 5. Evidencia: Validación de cantidad mayor a cero

<img src="Pasted image 20250722144347.png" width="550"/>

## 6. Evidencia: Validación de cantidad menor a 500 pruebas

<img src="Pasted image 20250722144508.png" width="550"/>

## 7. Evidencia: cantidad de pruebas en el módulo de pruebas y certificación

<img src="Pasted image 20250722144612.png" width="550"/>
