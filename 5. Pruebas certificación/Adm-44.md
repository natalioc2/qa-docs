## 1. Funcionalidad a Probar

**Habilitar pruebas de certificación**

*COMO usuario del sistema con rol Certificador*
*QUIERO habilitar la etapa de pruebas de certificación*
*PARA que las entidades puedan realizar las emisiones de facturas*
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

Verifica que la habilitación de la etapa de pruebas de certificación sea exitoso.

| ID  | Tipo de Prueba | Caso de Prueba                              | Entrada                                              | Resultado Esperado                                                           | Estado |
| :-: | :------------: | ------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------------------------------- | :----: |
|  1  |   Funcional    | Acceso al módulo de habilitación de pruebas | Ingreso al  módulo con rol diferente de CERTIFICADOR | El sistema valida y no muestra el botón "Habilitar pruebas de certificación" |   OK   |
|  2  |   Validación   | Habilitar pruebas de certificación          | Habilitación con el usuario con rol CERTIFICADOR     | El Sistema habilita las pruebas de certificación previamente configuradas.   |   OK   |
|  3  |   Funcional    | Pruebas de certificación                    | Pruebas de certificación habilitadas                 | Estado de aprobación PRUEBA_CERTIFICACION asignado                           |   OK   |


## 4. Evidencia: Acceso al modulo de habilitación de pruebas con rol diferente a CERTIFICADOR

<img src="Pasted image 20250723101615.png" width="550"/>

## 5. Evidencia: Confirmación de la habilitación de pruebas

<img src="Pasted image 20250723101657.png" width="550"/>

## 6. Evidencia: Cambio de estado

<img src="Pasted image 20250723101724.png" width="550"/>
