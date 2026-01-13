## 1. Funcionalidad a Probar

**Gestión de cuentas bancarias**

*Como USUARIO*
*Quiero registrar y editar las cuentas bancarias*
*Para poder utilizarlas en el registro de los trámites*

## 2. Datos de Prueba

Para la realización de las pruebas, se utilizaron los siguientes datos:

| N°  | Campo           | Valor                                                                       |
| :-: | --------------- | --------------------------------------------------------------------------- |
|  1  | Entidad         | Agencia de Gobierno Electrónico y Tecnologías de Información y Comunicación |
|  2  | Sistema Cliente | agetic-client12                                                             |
|  3  | Cuenta bancaria | 1000000333333                                                               |
|  4  | Rol             | Tecnico                                                                     |
|  5  | URL             | https://v3-ppe-adm-cert.preprod.agetic.gob.bo/                              |
|  6  | ambiente        | Cert-preprod                                                                |

## 3. Prueba Funcional - Registro exitoso

Verifica que el registro de una cuenta bancaria se registre correctamente
### Datos de Entrada:

## Casos de Prueba



|  ID  | Tipo de Prueba | Caso de Prueba                                                   | Entrada                                          | Resultado Esperado                                                         | Estado |
| :--: | -------------- | ---------------------------------------------------------------- | ------------------------------------------------ | -------------------------------------------------------------------------- | ------ |
| TC01 | Funcional      | Registro exitoso de un método de pago válido                     | Todos los campos llenos Correctamente            | Registro exitoso, mensaje de confirmación, datos visibles en lista         | OK     |
| TC02 | Validación     | Campo Obligatorio vacio                                          | Campo vacio                                      | Mensaje: el nombre es obligatorio                                          | OK     |
| TC03 | Validación     | Cuenta Bancaria ya existente                                     | Cuenta duplicada                                 | Mostrar mensaje por duplicidad                                             | OK     |
| TC04 | Funcional      | Cancelar registro antes de guardar                               | Llenar campos y presionar "cancelar"             | Limpiar formulario / no guardar cambios                                    | OK     |
| TC05 | Seguridad UI   | Valida que solo usuarios autorizados puedan acceder              | Usuario sin permiso                              | Mostrar Acceso denegado o redirección                                      | OK     |
| TC06 | Persistencia   | Verificar que la cuenta bancaria se almacene en la base de datos | Llenar y Guardar                                 | Verificación en la BD                                                      | OK     |
| TC07 | Integracion    | Cuenta Bancaria disponible en el momento de configurar           | Registrar cuenta bancaria y registrar un tramite | Cuenta bancaria aparece en la interfaz al momento de configurar un tramite | OK     |
|      |                |                                                                  |                                                  |                                                                            |        |
## Evidencia de la Prueba

TC01 - Registro exitoso de un método de pago válido

![[Pasted image 20250729142917.png]]

TC02 - Campo Obligatorio vacio

![[Pasted image 20250729143057.png]]

TC03 - Cuenta Bancaria ya existente

![[Pasted image 20250729143158.png]]






