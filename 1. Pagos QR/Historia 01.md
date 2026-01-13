Generar un código QR Directo para el pago (sin facturación) de un trámite o servicio

> Como CLIENTE
> Quiero generar un código QR desde la PPE
> Para posteriormente pagar un trámite o servicio solicitado en una entidad pública

## Servicio a Probar

`POST  https://<dominio>/api/transaccion/deuda/qr`

## Datos de prueba

Para la realización de las pruebas, se utilizaron los siguientes datos:

| N°  | Campo                  | Valor                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| :-: | ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|  1  | Sistema Cliente        | fndr-client01                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
|  2  | Token Autorización     | eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI0ODU5NTIzMCIsImV4cCI6MTc0NjA3MTk5OSwiaXNzIjoiM0dwbGZpNG9UMzZlSnFYY0o2ME9PSmU4VDFnVTZjbk4ifQ.oYjI5ygfCOlmF_efM1b0umTxeKZJrCvLxxhYRUkBlSQ                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|  3  | Token x-cpt            |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
|  4  | Información de Entrada | `{<br> "descripcion": "PAGO DE PRUEBA UMSA",<br> "codigoOrden": "PAGO-002269142826",<br> "datosPago": {<br>   "nombresCliente": "JUAN",<br>   "apellidosCliente": "PEREZ",<br>   "cuentaBancaria": "10000005579509",<br>   "numeroDocumentoCliente": "6543435",<br>   "fechaNacimientoCliente": "1988-06-08",<br>   "montoTotal": 810,<br>   "moneda": "BOB",<br>   "tipoCambioMoneda": 1<br> },<br> "productos": [<br>   {<br>           <br>           "descripcion": "Registro de documentos varios",<br>           "precioUnitario": 810,<br>           "unidadMedida": 58,          <br>           "cantidad": 1<br>       }<br> ]<br>}` |
|     |                        |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |

## Prueba Funcional - Registro exitoso

verifica que el servicio genere un qr correctamente
### Datos de entrada

```json
{
 "descripcion": "PAGO DE PRUEBA UMSA",
 "codigoOrden": "PAGO-002269142826",
 "datosPago": {
   "nombresCliente": "JUAN",
   "apellidosCliente": "PEREZ",
   "cuentaBancaria": "10000005579509",
   "numeroDocumentoCliente": "6543435",
   "fechaNacimientoCliente": "1988-06-08",
   "montoTotal": 810,
   "moneda": "BOB",
   "tipoCambioMoneda": 1
 },
 "productos": [
   {           
           "descripcion": "Registro de documentos varios",
           "precioUnitario": 810,
           "unidadMedida": 58,          
           "cantidad": 1
    }
 ]
}
```

### Resultado Esperado

Código: `201 Created`
Respuesta: `{ "idPago": "abc123", "estado": "registrado" }`

## Prueba de Validación - Campo requerido

Verifica que el sistema rechace la solicitud si falta un campo obligatorio.

### Entrada

```json
{
 "descripcion": "PAGO DE PRUEBA UMSA",
 "codigoOrden": "PAGO-002269142826",
 "datosPago": {
   "nombresCliente": "JUAN",
   "apellidosCliente": "PEREZ",
   "numeroDocumentoCliente": "6543435",
   "fechaNacimientoCliente": "1988-06-08",
   "montoTotal": 810,
   "moneda": "BOB",
   "tipoCambioMoneda": 1
 },
 "productos": [
   {           
           "descripcion": "Registro de documentos varios",
           "precioUnitario": 810,
           "unidadMedida": 58,          
           "cantidad": 1
    }
 ]
}
```

### Resultado Esperado

Código: `400 Bad Request`
Mensaje: `"El campo 'monto' es requerido."`

## 3. Prueba de Seguridad - Token invalido

Asegura que no se permita el acceso sin token válido.

### Encabezado

Authorization: `Bearer token_invalido`

### Resultado Esperado

Código: `401 Unauthorized`
Mensaje: `"Token inválido o expirado."`

## 4. Prueba de Código de estado HTTP Correcto

Verifica que el código HTTP sea coherente con el resultado.

Entrada correcta: retorna `201`
Entrada inválida: retorna `400`
Sin autenticación: retorna `401`

## 5.  curl del servicio utilizado

```js
curl --location 'https://ppe.demo.agetic.gob.bo/api/transaccion/deuda/qr' \
--header 'x-cpt-authorization;' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI0ODU5NTIzMCIsImV4cCI6MTc0NjA3MTk5OSwiaXNzIjoiM0dwbGZpNG9UMzZlSnFYY0o2ME9PSmU4VDFnVTZjbk4ifQ.oYjI5ygfCOlmF_efM1b0umTxeKZJrCvLxxhYRUkBlSQ' \
--data '{
 "descripcion": "PAGO DE PRUEBA UMSA",
 "codigoOrden": "PAGO-002269142826",
 "datosPago": {
   "nombresCliente": "JUAN",
   "apellidosCliente": "PEREZ",
   "cuentaBancaria": "10000005579509",
   "numeroDocumentoCliente": "6543435",
   "fechaNacimientoCliente": "1988-06-08",
   "montoTotal": 810,
   "moneda": "BOB",
   "tipoCambioMoneda": 1
 },
 "productos": [
   {           
           "descripcion": "Registro de documentos varios",
           "precioUnitario": 810,
           "unidadMedida": 58,          
           "cantidad": 1
    }
 ]
}'
```

