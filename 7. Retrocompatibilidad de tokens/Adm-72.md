## 1. Funcionalidad a Probar

**Compatibilidad token PPTEv1 xcpt en PPEv3**

*COMO TÉCNICO.*
*QUIERO poder utilizar un token generado en la PPTEv1 en la PPEv3.*
*PARA poder procesar el pago de tipo CPT.*

## 2. Datos de Prueba

| N°  | Dato       | Nombre                                         |
| :-: | ---------- | ---------------------------------------------- |
|  1  | Entidad    | Instituto Nacional de Reforma Agraria - INRA   |
|  2  | Sistema    | LEGADO PPTE - INRA                             |
|  3  | Rol        | Técnico                                        |
|  4  | Componente | DEMO                                           |
|  5  | Ambiente   | https://pasarela3-adm.demo.agetic.gob.bo/admin |
|  6  | Tramite    | Solicitud de CC en linea                       |
|  7  | Método     | CPT LEGADO                                     |
| 87  | Token      | <token_ltramite>                               |
## 3. Prueba Funcional

Verifica que la generación del "Código de pago de tramite - CPT" sea exitosa, utilizando el nuevo token generado y de esta manera probar la retrocompatibilidad.

*Servicio utilizado para la retro-compatibilidad*

```json
curl --location 'https://pptev3.demo.agetic.gob.bo/pagos-api/codigosPagoTramites' \
--header 'Authorization: JWT <token_tramite>' \
--header 'Content-Type: application/json' \
--data '{
    "numeroDocumento": "207210027",
    "tipoDocumento": "CI",
    "nombre": "juan perez",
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
    "cpt": "9032-4643-1255",
    "idCpt": "9689",
    "tramiteId": "234",
    "inicioVigencia": "2025-07-25T04:00:00.000Z",
    "finVigencia": "2025-07-26T04:00:00.000Z"
}
```

## 5. Pago del CPT

Servicio utilizado pata el pago del CPT

```json
curl --location 'https://fake-soap.demo.agetic.gob.bo/pagar' \
--header 'Content-Type: application/json' \
--data '{
"cpt": "903246431255"
}'
```

```json
{
	"result": {
	"mensaje": "EL tramite fue pagado exitosamente."
	}
}
```

## 5. Evidencia: detalle del trámite

<img src="Pasted image 20250725154314.png" width="550"/>

## 6. Evidencia: Lista de transacciones CPT

<img src="Pasted image 20250725154424.png" width="550"/>

## Evidencia: Detalle de pago

<img src="Pasted image 20250725154451.png" width="550"/>


JWT eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJBR0VUSUMiLCJpYXQiOjE3NTM0NzQ4OTAsImlkVXN1YXJpb0FwbGljYWNpb24iOjYsImlkVHJhbWl0ZSI6Ijk3In0.8mgWwo1MXc5nOSRR0Q-fHSzsf_YO1GotUK5wjrQdm9M


JWT eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJBR0VUSUMiLCJpYXQiOjE3NTM0NzUyODgsImlkVXN1YXJpb0FwbGljYWNpb24iOjYsImlkVHJhbWl0ZSI6IjM1OCJ9.bjSxjqIlENchSiNT0FDiGyHNQliRsLYIw1TnUM-Y7Q0

JWT eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJBR0VUSUMiLCJpYXQiOjE3NTM3MjM0NTUsImlkVXN1YXJpb0FwbGljYWNpb24iOjYsImlkVHJhbWl0ZSI6Ijk3In0.itio5By1Zl_R4DZ4NrxnJgip3EK0sN7ixIGep4GD9LU