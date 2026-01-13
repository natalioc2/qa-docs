## 1. Funcionalidad a Probar

**Inclusión del nuevo campo en reportes de pago**

*COMO usuario del sistema de la PPE*
*QUIERO contar con una columna adicional en el reporte de pagos en formato CSV,*
*PARA que pueda realizar la trazabilidad completa de los datos exportados.*

## 2. Datos de Prueba

### **PPE-v2**

| N°  | Dato           | Nombre                                                                      |
| :-: | -------------- | --------------------------------------------------------------------------- |
|  1  | Entidad        | Agencia de Gobierno Electrónico y Tecnologías de Información y Comunicación |
|  2  | Sistema        | agetic-client01                                                             |
|  3  | Rol            | Administrador / Técnico / soporte                                           |
|  4  | ambiente       | V2 - Demo                                                                   |
|  5  | Transacción    | 59687583/59687584/59687585/59687586/59687587                                |
|  6  | Método de pago | QR                                                                          |

---

### **PPE-v3**

| N°  | Dato           | Nombre                                       |
| :-: | -------------- | -------------------------------------------- |
|  1  | Entidad        | Universidad Mayor de San Andrés              |
|  2  | Sistema        | umsa-client01                                |
|  3  | Rol            | Administrador / Técnico / soporte            |
|  4  | ambiente       | V3 - Cert preprod                            |
|  5  | Transaccion    | 76383595/76383596/76383597/76383598/76383599 |
|  6  | Método de pago | QR                                           |

## 3. Evidencia de la Prueba PPE-V2

***Listado de transacciones***

<img src="Pasted image 20250714144533.png" width="550"/>


***Reporte Archivo CSV*** 

<img src="Pasted image 20250714144601.png" width="550"/>

## 4. Evidencia de la Prueba PPE-V3

***Listado de Transacciones***

<img src="Pasted image 20250714145001.png" width="550"/>



***Reporte Archivo CSV***

<img src="Pasted image 20250714145011.png" width="550"/>

