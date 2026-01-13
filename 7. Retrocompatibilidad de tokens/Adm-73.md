## 1. Funcionalidad a Probar

**Compatibilidad token PPTEv1 xcpt en PPTEv2**

*COMO TÉCNICO.*
*QUIERO poder utilizar un token generado en la PPTEv1 en la PPTEv2.*
*PARA poder procesar el pago de tipo CPT.*

## 2. Datos de Prueba

| N°  | Dato       | Nombre                                                                      |
| :-: | ---------- | --------------------------------------------------------------------------- |
|  1  | Entidad    | Agencia de Gobierno Electrónico y Tecnologías de Información y Comunicación |
|  2  | Sistema    | agetic-client02                                                             |
|  3  | Rol        | Administrador / Técnico / soporte                                           |
|  4  | Componente | CERT-PREPROD                                                                |
|  5  | Ambiente   | http://v3-ppe-adm-cert.preprod.agetic.gob.bo                                |
|  6  | Método     | Facturación                                                                 |
## 3. Prueba Funcional

Verifica que la generación del "Código de pago de tramite - CPT" sea exitosa, utilizando el token generado en la PPTEv1 y de esta manera probar la retrocompatibilidad.

*Servicio utilizado para la retro-compatibilidad*

```json
curl --location 'https://demo-ppte.agetic.gob.bo/pagos-api/codigosPagoTramites' \
--header 'Authorization: JWT <token_tramite>' \
--header 'Content-Type: application/json' \
--data '{
    "numeroDocumento": "207210027",
    "tipoDocumento": "CI",
    "nombre": "Juan Lopez",
    "fechaNacimiento": "19/09/1966",
    "complemento": "",
    "transicion": "crear",
    "monto": [
        {
        "cuenta": "10000012345678",
        "monto": "520"
        }
    ]
}'
```

## 4. Resultado del servicio

Utilizando el token del sistema cliente, se genero el respectivo CPT correctamente

```json
{
    "cpt": "0056-8909-3067",
    "idCpt": 11307,
    "tramiteId": 358,
    "inicioVigencia": "2025-07-28T04:00:00.000Z",
    "finVigencia": "2025-08-04T04:00:00.000Z"
}
```

## 5. Pago del CPT

Servicio utilizado pata el pago del CPT

```json
https://demo-ppte.agetic.gob.bo/cliente
}'
```

## 5. Evidencia: Obtención del token

<img src="Pasted image 20250728135609.png" width="550"/>

## 6. Evidencia: Pago del CPT generado

<img src="Pasted image 20250728135829.png" width="550"/>
