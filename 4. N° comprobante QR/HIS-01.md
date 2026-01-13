## 1. Funcionalidad a Probar

**Registro automático del nuevo campo enviado por BUSA**

*COMO sistema PPE,*
*QUIERO registrar automáticamente en la base de datos el nuevo campo incluido en la respuesta*
*del servicio SOAP del BUSA,*
*PARA que dicho dato esté disponible para su uso en notificaciones, reportes y filtros posteriores.*

## 2. Datos de Prueba

### **PPE-v2**

> Para la realización de las pruebas, se utilizó el siguiente servicio de consulta de datos:

```go
https://<url-base-servicio-ppe/consulta/estado/<codigoTransaccion>
```


| N°  | Dato           | Nombre                                                                      |
| :-: | -------------- | --------------------------------------------------------------------------- |
|  1  | Entidad        | Agencia de Gobierno Electrónico y Tecnologías de Información y Comunicación |
|  2  | Sistema        | agetic-client01                                                             |
|  3  | Rol            | Administrador / Técnico / soporte                                           |
|  4  | servicio       | https://ppe.demo.agetic.gob.bo/consulta/estado/59687583                     |
|  5  | ambiente       | V2 - Demo                                                                   |
|  6  | Transacción    | 59687583                                                                    |
|  7  | Método de pago | QR                                                                          |

---

### **PPE-v3**

> Para la realización de las pruebas, se utilizó el siguiente servicio de consulta de datos:

```go
https://<url-base-servicio-ppe/consulta/estado/<codigoTransaccion>
```


| N°  | Dato           | Nombre                                                             |
| :-: | -------------- | ------------------------------------------------------------------ |
|  1  | Entidad        | Universidad Mayor de San Andrés                                    |
|  2  | Sistema        | umsa-client01                                                      |
|  3  | Rol            | Administrador / Técnico / soporte                                  |
|  4  | servicio       | https://v3-ppe-cert.preprod.agetic.gob.bo/consulta/estado/76383595 |
|  5  | ambiente       | V3 - Cert preprod                                                  |
|  6  | Transaccion    | 76383595                                                           |
|  7  | Método de pago | QR                                                                 |
## 3. Respuesta del servicio

```json
// ppe-v2

{
    "finalizado": true,
    "mensaje": "Registro(s) obtenido(s) con exito!",
    "datos": {
        "codigoOrden": "agetic01-1752513161762",
        "metodoPago": "QR",
        "total": "9691.00",
        "moneda": "BOB",
        "fecha": "2025-07-14T17:23:32.000Z",
        "estado": "PROCESADO",
        "detalleMedioPago": {
            "idQr": "25071401014131304833",
            "finVigencia": null,
            "nroComprobante": "60279201"
        }
    }
}
```

```json
// ppe-v3

{
    "finalizado": true,
    "mensaje": "Registros obtenidos con éxito.",
    "datos": {
        "codigoOrden": "umsa01-1752497840574",
        "metodoPago": "QR",
        "total": "9679.00",
        "moneda": "BOB",
        "fecha": "2025-07-14T13:01:10.000Z",
        "estado": "PROCESADO",
        "detalleMedioPago": {
            "idQr": "25071401014085740250",
            "finVigencia": null,
            "nroComprobante": "79951501"
        }
    }
}
```

## 4. Evidencia de la Prueba

**PPE-V2**

<img src="Pasted image 20250714134613.png" width="500"/>


**PPE-V3**

<img src="Pasted image 20250714110221.png" width="500"/>

