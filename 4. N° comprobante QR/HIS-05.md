## 1. Funcionalidad a Probar

**Filtro en el módulo de consulta de pagos, pagos y facturación**

*COMO usuario del sistema de la PPE,*
*QUIERO poder aplicar un filtro por el nuevo campo en el módulo de consulta / reportes de*
*pagos, pagos y facturación*
*PARA consultar pagos relacionados a ese valor.*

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

## 3. Filtro y resultado en  el módulo de consulta PPE-V2


***Filtro en el campo "método de pago"***

<img src="Pasted image 20250714152520.png" width="550"/>

***Filtro en el campo "numero de comprobante"***

<img src="Pasted image 20250714152538.png" width="550"/>


## 4. Filtro y resultado en  el módulo de consulta PPE-V3

***Filtro en el campo "método de pago"***

<img src="Pasted image 20250714152551.png" width="550"/>

***Filtro en el campo "numero de comprobante"***

<img src="Pasted image 20250714152600.png" width="550"/>

## 5. Detalle de pago "módulo de pagos" - PPE v2


<img src="Pasted image 20250714154144.png" width="550"/>


## 6. Detalle de pago "módulo de pagos" - PPE v3

<img src="Pasted image 20250718151236.png" width="550"/>

## 7. Detalle de pago "módulo de pagos y facturación" - PPE v2

<img src="Pasted image 20250718151805.png" width="550"/>

## 8. Detalle de pago "módulo de pagos y facturación" - PPE v3

<img src="Pasted image 20250718151813.png" width="550"/>
