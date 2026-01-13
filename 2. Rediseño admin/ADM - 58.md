## 1. Funcionalidad a Probar

**Gestión de respuestas (notificaciones al sistema cliente) para PPTE - CPT**

*COMO USUARIO* 
*QUIERO registrar y editar las respuestas (notificaciones al sistema cliente)* 
*PARA poder utilizarlas en el registro de los trámites*

## 2. Datos de Prueba

Para la realización de las pruebas, se utilizaron los siguientes datos:

| N°  | Dato     | Nombre                                    |
| :-: | -------- | ----------------------------------------- |
|  1  | Entidad  | Ministerio de Relaciones Exteriores       |
|  2  | Sistema  | LEGADO PPTE - MRE                         |
|  3  | Rol      | TECNICO                                   |
|  4  | url      | https://v3-ppe-adm.preprod.agetic.gob.bo/ |
|  5  | Ambiente | PREPROD                                   |
|  6  | Usuario  | 3880446283                                |

## 3. Prueba Funcional - configuración exitoso

Verifica que el registro y edición de end-points de notificación se realicen exitosamente.

|  ID  | Tipo de Prueba | Caso de Prueba                                | Entrada                                    | Resultado Esperado                                                 | Estado |
| :--: | -------------- | --------------------------------------------- | ------------------------------------------ | ------------------------------------------------------------------ | ------ |
| TC01 | Funcional      | Registrar una nueva respuesta para el tramite | Todos los campos llenados correctamente    | Registro exitoso, mensaje de confirmación, datos visibles en lista | OK     |
| TC02 | Validacion     | Registrar con datos obligatorios en blanco    | Dejar campos en blanco                     | mensaje de validacion en cada campo                                | OK     |
| TC03 | Funcional      | Editar datos registrados                      | Eliminar datos registrados                 | Mensaje de validación, desplegado en cada campo.                   | OK     |
| TC04 | Funcional      | Vizualizar Respuesta PPTE                     | Vizualizar con rol SOPORTE o ADMINISTRADOR | El sistema muestra datos de solo lectura.                          | OK     |

## 4. Evidencia de la Prueba: Registro de una nueva respuesta

<img src="Pasted image 20250729160917.png" width="550"/>

## 5. Evidencia: Mensaje de registro exitoso

<img src="Pasted image 20250729161354.png" width="550"/>

## 6. Evidencia: Validación de campos obligatorios

<img src="Pasted image 20250729160956.png" width="550"/>

## 7. Evidencia: Editar respuesta con validación

<img src="Pasted image 20250729161114.png" width="550"/>
