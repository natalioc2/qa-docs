# PLAN DE PRUEBAS
## 1. Funcionalidad a Probar

**Validación con CAPTCHA invisible en endpoints de la PPE**

*COMO usuario de la PPE
QUIERO que todos los endpoints protegidos con google reCapcha sean reemplazados
mediante la solución Mosparo
PARA asegurar que únicamente personas reales puedan interactuar con la plataforma,
evitando accesos automatizados, sin afectar la experiencia de uso del sistema.*

## 2. Datos de Prueba

| N°  | Dato       | Nombre                                                                       |
| :-: | ---------- | ---------------------------------------------------------------------------- |
|  1  | Entidad    | Agencia de Gobierno Electrónico de Tecnologías de Información y Comunicación |
|  2  | Sistema    | agetic-client30                                                              |
|  3  | Rol        | Técnico                                                                      |
|  4  | Componente | PREPROD                                                                      |
|  5  | Ambiente   | https://ppe-v3-adm.preprod.agetic.gob.bo/adm                                 |
|  6  | Tramite    | Pago de titulaciones                                                         |
|  7  | Método     | CPT                                                                          |
| 87  | Token      | <token_ltramite>                                                             |
## 3. Prueba Funcional

Verifica que la protección de los end-points  sea exitosa.

*Servicio utilizado

```json
curl --location 'https://ppe-v3.preprod.agetic.gob.bo/transaccion/deuda' \
--header '<x-cpt-token>' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer <Token> ' \
--data '{
    "descripcion": "agetic30 - recapcha",
    "codigoOrden": "{{uniqueNumber}}",
    "datosPago": {
        "nombresCliente": "{{nombre}}",
        "apellidosCliente": "{{apellido}}",
        "cuentaBancaria": "10000004678328",
        
        "numeroDocumentoCliente": "{{ci_numero}}",
        "fechaNacimientoCliente": "1988-06-08",
        "montoTotal": {{randomNumber}},
        "moneda": "BOB",
        "tipoCambioMoneda": 1
    },
    "productos": [
        {
            "actividadEconomica": "620100",
            "descripcion": "Registro de documentos varios",
            "precioUnitario": {{randomNumber}},
            "unidadMedida": 58,
            "cantidad": 1
        }
    ]
}'
```

## 4. Resultado del servicio

Utilizando el servicio, vemos que se genera el respectivo enlace de la Pasarela PPE

```json
{
    "finalizado": true,
    "mensaje": "Registro creado con exito!",
    "datos": {
        "codigoTransaccion": "15178768",
        "urlRedireccion": "https://ppe-v3.preprod.agetic.gob.bo/ppe/transaccion?id=<token>"
    }
}
```

## 5. Evidencia: detalle del trámite

### Pantalla de verificación del re-capcha

<img src="Pasted image 20250930123059.png" width="550"/>

### Acceso a la Pasarela de Pagos del Estado

<img src="Pasted image 20250930123204.png" width="550"/>
