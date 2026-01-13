## 1. Funcionalidad a Probar

**Inclusión del nuevo campo en las notificaciones de pagos QR**

*COMO usuario del sistema con rol TECNICO,*
*QUIERO contar con la notificación de pago por método QR que incluya el nuevo campo “nroComprobante” proveniente del BUSA,*
*PARA que pueda contar con toda la información relevante de la transacción.**

## 2. Datos de Prueba

### **PPE-v2**

> Para la realización de las pruebas, se utilizó el siguiente servicio de consulta de datos:

```go
https://endpoint.sistema.cliente/:codigoSeguimiento
```


| N°  | Dato           | Nombre                                                                      |
| :-: | -------------- | --------------------------------------------------------------------------- |
|  1  | Entidad        | Agencia de Gobierno Electrónico y Tecnologías de Información y Comunicación |
|  2  | Sistema        | agetic-client01                                                             |
|  3  | Rol            | Administrador / Técnico / soporte                                           |
|  4  | Notificación   | https://cliente-ppe.agcs.agetic.gob.bo/pago/notificacion/59687583           |
|  5  | ambiente       | V2 - Demo                                                                   |
|  6  | Transacción    | 59687583                                                                    |
|  7  | Método de pago | QR                                                                          |

---

### **PPE-v3**

> Para la realización de las pruebas, se utilizó el siguiente servicio de consulta de datos:

```go
https://endpoint.sistema.cliente/:codigoSeguimiento
```


| N°  | Dato           | Nombre                                                            |
| :-: | -------------- | ----------------------------------------------------------------- |
|  1  | Entidad        | Universidad Mayor de San Andrés                                   |
|  2  | Sistema        | umsa-client01                                                     |
|  3  | Rol            | Administrador / Técnico / soporte                                 |
|  4  | Notificación   | https://cliente-ppe.agcs.agetic.gob.bo/pago/notificacion/76383595 |
|  5  | ambiente       | V3 - Cert preprod                                                 |
|  6  | Transaccion    | 76383595                                                          |
|  7  | Método de pago | QR                                                                |
## 3. Evidencia de la Prueba

**PPE-V2**

<img src="Pasted image 20250714140356.png" width="300"/>

**PPE-V3**

<img src="Pasted image 20250714140638.png" width="300"/>


