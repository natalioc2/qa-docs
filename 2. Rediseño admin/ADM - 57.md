## 1. Funcionalidad a Probar

**Registro de Tramites**

*Como USUARIO *
*Quiero registrar los tramites asociados a un CPT 
*Para poder gestionar desde PPE*

## 2. Datos de Prueba

Para la realización de las pruebas, se utilizaron los siguientes datos:


| N°  | Dato     | Nombre                                                                      |
| :-: | -------- | --------------------------------------------------------------------------- |
|  1  | Entidad  | Agencia de Gobierno Electrónico y Tecnologías de Información y Comunicación |
|  2  | Sistema  | AGETIC-012                                                                  |
|  3  | Rol      | Técnico                                                                     |
|  4  | url      | https://v3-ppe-adm-cert.preprod.agetic.gob.bo/                              |
|  5  | ambiente | cert- preprod                                                               |
|     |          |                                                                             |

## 3. Prueba Funcional - Registro de tramite exitoso
Registrar tramite

|  ID   | Tipo de Prueba | Caso de Prueba                                                   | Entrada                                                   | Resultado Esperado                                                 | Estado |
| :---: | -------------- | ---------------------------------------------------------------- | --------------------------------------------------------- | ------------------------------------------------------------------ | ------ |
| TC01  | Funcional      | Registro exitoso  creación de nuevo tramite                      | Todos los campos llenados Correctamente                   | Registro exitoso, mensaje de confirmación, datos visibles en lista | OK     |
| TC02  | Validacion     | Registro con datos incompletos                                   | dejar campos vacios                                       | Mensaje: el nombre es obligatorio                                  | OK     |
| TC03  | Reglas         | mostrar cuentas bancarias solo activas al crear un nuevo tramite | mostrar lista de cuentas                                  | casilla cuenta bancaria debe desplegar solo las cuentas activas    | OK     |
| TC 04 | Funcional      | editar un tramite nuevo sin haberse usado anteriormente          | llenar campos a editar                                    | Mensaje de confirmacion                                            | OK     |
| TC 05 | Regla          | editar un tramite ya utilizado anteriormente                     | llenar campos a editar                                    | Mensaje informativo (no se úede editar un tramite ya utilizado)    | OK     |
| TC 06 | Funcional      | Visualizar token de autorizacion                                 | seleccionar tramite y precionar el boton Ver credenciales | mostrar token de acceso generado para el tramite                   | OK     |




## Evidencia de la Prueba


TC01- Registro exitoso  creación de nuevo tramite
![[Pasted image 20250729135739.png]]

## Evidencia de la Prueba

### CTC -02 - Registro de tramite con casillas vacías


![[Pasted image 20250729135804.png]]

## Evidencia de la Prueba

### TC03- Captura de pantalla Registro de tramite con cuenta inactiva

![[Pasted image 20250804161937.png]]

![[Pasted image 20250804162000.png]]
## Evidencia de la Prueba

### TC04- Captura de pantalla Editar tramite nuevo sin uso

![[Pasted image 20250707130516.png]]

## Evidencia de la Prueba

TC05-Captura de pantalla Editar tramite ya utilizado

![[Pasted image 20250707130551.png]]

