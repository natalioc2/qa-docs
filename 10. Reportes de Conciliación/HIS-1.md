## 1. Funcionalidad a Probar

**Conciliación de reportes de pagos QR y CPT**

*Como usuario con rol de SOPORTE o BUSA_REPORTES,
Quiero generar reportes de conciliación de pagos QR y CPT en un rango de fecha y hora
específico,
Para identificar las transacciones conciliadas y disponer de la información.*

## 2. Datos de Prueba

| N°  | Dato           | Nombre                                                                       |
| :-: | -------------- | ---------------------------------------------------------------------------- |
|  1  | Entidad        | Agencia de Gobierno Electrónico de Tecnologías de Información y Comunicación |
|  2  | Sistema        | agetic-client02 / agetic-client04                                            |
|  3  | Rol            | TECNICO / ADMINISTRADOR / BUSA_REPORTES                                      |
|  4  | Componente     | CERT-PREPROD                                                                 |
|  5  | Ambiente       | https://ppe-v3-adm.preprod.agetic.gob.bo/adm                                 |
|  6  | Tramite        | Pago de titulaciones                                                         |
|  7  | Método de pago | CPT / QR                                                                     |
| 87  | Token          | <token_ltramite>                                                             |
## 3. Prueba Funcional

Verifica que la url de la PPE de pago sea generado exitosamente y que los respectivo reportes de pagos por CPT y QR se muestran en el reporte de conciliación con los roles respectivos.

*Servicio utilizado

```json
curl --location 'https://<dominio-ppe>/transaccion/deuda' \
--header 'x-cpt-authorization: <Token Autorizacion>' \
--header 'Content-Type: application/json' \
--header 'Authorization: < Token Bearer>' \
--data '{
    "descripcion": "PAGO DE PRUEBA AGETIC",
    "codigoOrden": "agetic02-1762433752691",
    "datosPago": {
        "nombresCliente": "Juan",
        "apellidosCliente": "López",
        
        "cuentaBancaria": "10000004678328",
        "numeroDocumentoCliente": "52493263",
        "fechaNacimientoCliente": "1988-06-08",
        "montoTotal": 2000,
        "moneda": "BOB",
        "tipoCambioMoneda": 1
    },
    "productos": [
        {
            "actividadEconomica": "620100",
            "codigoSin": "99100",
            "codigo": "JN-PROD 001",
            "descripcion": "MANTENIMIENTO DE SISTEMA ABC",
            "precioUnitario": 250,
            "unidadMedida": 62,
            "montoDescuento": 20,
            "cantidad": 1
        },
        {
            "actividadEconomica": "620100",
            "codigoSin": "99100",
            "codigo": "ab-0001",
            "descripcion": "SISTEMA DE FACTURACIÓN DE ESCRITORIO",
            "precioUnitario": 1500,
            "unidadMedida": 58,
            "montoDescuento": 150,
            "cantidad": 2
        }
    ],
    "facturacion": {
        "municipio": "EL ALTO",
        "departamento": "LA PAZ",
        "telefono": "24570000",
        "razonSocial": "López",
        "tipoDocumentoIdentidad": 1,
        "documentoIdentidad": "52493263",
        
        "montoTotal": 3000,
        "montoDescuentoAdicional": 80,
        "montoGiftcard": 1000,
        "tipoCambio": 1,
        "documentoSector": 1
    }
}'
```

## 4. Resultado del servicio

Utilizando el servicio, vemos que se genera el respectivo enlace de la Pasarela PPE

```json
{
    "finalizado": true,
    "mensaje": "Registro creado con exito!",
    "datos": {
        "codigoTransaccion": "76693492",
        "urlRedireccion": "https://v3-ppe-cert.preprod.agetic.gob.bo/ppe/transaccion?id=AyVcVcypKUBka99whuSLsJtTf5Wx3nBJt"
    }
}
```

## 5. Evidencia: Reportes de conciliación

### Interfaz de reporte de conciliación de pagos rol BUSA_REPORTES

<img src="Pasted image 20251106095411.png" width="550"/>

### Reporte de conciliación de pagos por QR

<img src="Pasted image 20251106095624.png" width="550"/>
### Reporte de conciliación de pagos por CPT

<img src="Pasted image 20251106095817.png" width="550"/>
