**Entidad:** Instituto Nacional de Reforma Agraria - INRA
**Nombre Sistema Cliente:** LEGADO PPTE - INRA
**Código de sistema:** INRA

| Carnet  | Nombre                | correo              | contraseña   | Institucion                                                           | Rol     |
| ------- | --------------------- | ------------------- | ------------ | --------------------------------------------------------------------- | ------- |
| 9272285 | VANESSA JIMENEZ FUROY | 9272285@yopmail.com | Nuevousuario | Responsable de Sistemas 2  -<br>Instituto Nacional de Reforma Agraria | TECNICO |

---

**HEADERS**

**Authorization:** 
JWT eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZFRyYW1pdGUiOiIxOTUiLCJpZFNpc3RlbWFDbGllbnRlIjoiNzA5Y2JjM2EtZWIxYi00Yjg5LTg3N2QtMWJjNDhiZTgwMjYyIiwiaWF0IjoxNzIyNDU1NjIxLCJpc3MiOiJNaWdyYWNpb24ifQ.-x-kkPe_oW7YmxE9rtTzxM5EYTGesKiU94oThHyGIPU

**Content-Type:** application/json

---

**BODY**
{    
	"numeroDocumento": "259540527",   
	"tipoDocumento": "CI",    
	"nombre": "Carlos Castro",   
	"fechaNacimiento": "19/09/1966",     
	"complemento": "",   
	"transicion": "crear",     
	"monto": 
	[        
		{   
		"cuenta": "10000012345678",       
		"monto": "100"      
	  }  
	]
}

---


Lista de tramites con token actualizados:

1  - SOLICITUD CERTIFICADO CATASTRAL EN LINEA      eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZFRyYW1pdGUiOiIxOTUiLCJpZFNpc3RlbWFDbGllbnRlIjoiNzA5Y2JjM2EtZWIxYi00Yjg5LTg3N2QtMWJjNDhiZTgwMjYyIiwiaWF0IjoxNzIyNDU1NjIxLCJpc3MiOiJNaWdyYWNpb24ifQ.-x-kkPe_oW7YmxE9rtTzxM5EYTGesKiU94oThHyGIPU

2           eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZFRyYW1pdGUiOiIyMzQiLCJpZFNpc3RlbWFDbGllbnRlIjoiNzA5Y2JjM2EtZWIxYi00Yjg5LTg3N2QtMWJjNDhiZTgwMjYyIiwiaWF0IjoxNzIyNDU1NjIxLCJpc3MiOiJNaWdyYWNpb24ifQ.b2hFn3sSzJE5sq5PqBzgaC1W1TR5swhVtmQ-wU2i7hY


---
**RESPUESTA GENERADA

{
	"cpt": "8499-5031-2186",
	"idCpt": "9632",
	"tramiteId": "195",
	"inicioVigencia": "2025-05-20T04:00:00.000Z",
	"finVigencia": "2025-05-27T04:00:00.000Z"
}




https://pptev3.demo.agetic.gob.bo/pagos-api/codigosPagoTramites   post
https://fake-soap.demo.agetic.gob.bo/pagar  (Pagar CPT)