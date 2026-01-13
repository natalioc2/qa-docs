## 1. INTRODUCCIÓN

Este documento describe el Plan de Pruebas para el proyecto de la Pasarela de Pagos del Estado (PPE) y el Servicio de Emisión de Facturas Electrónicas (SEFE), con el objetivo de asegurar que las plataformas cumplan con los requisitos funcionales definidos. Las pruebas se llevarán a cabo para verificar la correcta integración con los sistemas clientes de las entidades públicas, el Banco Unión, los procesadores de pagos y el Servicio de Impuestos Nacionales (SIN).

## 2. ALCANCE DE LAS PRUEBAS

Este plan de pruebas abarca los siguientes documentos de especificación funcional:

- Integración de pagos QR en la Pasarela de pagos del estado (PPE),
- Re diseño del Administrador para concluir la integración con la PPTE,
- Módulo de Reportes,
- Compatibilidad de tokens xcpt de la PPTEv1 a PPEv3, 
- Facturación - Actualización en el flujo la verificación de facturación,
- Administrador de la PPE y el SUFE Módulo de pruebas y certificación.

### 2.1 Funcionalidades

El presente plan de pruebas contempla las siguientes funcionalidades, de acuerdo con los documentos de especificación funcional antes mencionados:

1. **Integración de pagos QR en la Pasarela de pagos del estado (PPE)**
	- [x] Generar un código QR Directo para el pago (sin facturación) de un trámite o servicio
2. **Rediseño del Administrador para concluir la integración con la PPTE,**
	- [x] ADM - 54 Cambio de modalidad de pago,  
	- [x] ADM - 55 Gestión de cuentas bancarias,
	- [x] ADM - 56 Gestión de respuestas (notificaciones al sistema cliente),
	- [x] ADM - 57 Registro de trámites,
	- [x] ADM - 58 Gestión de respuestas (notificaciones al sistema cliente) para PPTE - CPT,   
	- [x] ADM - 59 Registro de trámites CPT legado,    
	- [x] ADM - 60 Configuración de pagos por código QR,
	- [x] ADM - 61 Configuración de pagos por código tarjeta de crédito/débito,
	- [x] ADM - 62 Configuración para la facturación electrónica,
	- [ ] ADM - 63 Gestión de Sucursales y puntos de venta,
	- [x] ADM - 64 Autorizar solicitud de aprobación,
	- [x] ADM - 65 Adición de filtros en el reporte de pagos,
	- [ ] ADM - 66 Adición de filtros en el reporte de facturación,
	- [x] ADM - 67 Autenticación con ciudadanía digital
3. **Módulo de Reportes**
	- [x] REP - 01 Visualizar el registro de los pagos,
	- [x] REP - 02 Filtrar información de pagos
	- [ ] REP - 03 Actualización de información de pago
	- [x] REP - 04 Descargar reporte
	- [ ] REP - 05 Visualizar el registro de facturas de un sistema cliente
	- [ ] REP - 06 Buscar y filtrar información de facturas
	- [ ] REP - 07 Actualización de información de facturación
	- [ ] REP - 08 Descarga de reportes de facturación en CSV
	- [ ] REP - 09 Visualizar el registro de pagos y facturas de un sistema cliente
	- [ ] REP - 10 Buscar y filtrar información de los pagos y facturas
	- [ ] REP - 11 Descarga de reportes de pagos y facturas en CSV
	- [ ] REP - 12 Visualizar el detalle de un pago específico de un sistema cliente
	- [ ] REP - 13 Consultar estado de pagos al origen de pago
	- [ ] REP - 14 Volver a notificar un pago
	- [ ] REP - 15 Ver detalle de facturación
	- [ ] CON-01 Reporte diario de conciliación
	- [ ] CON - 02 API para el reporte de conciliación
4. Integración de pagos QR en la Pasarela de pagos del estado (PPE)**
	- [x] HIS-1 Registro automático del nuevo campo enviado por BUSA
	- [x] HIS-2 Inclusión del nuevo campo en las notificaciones de pagos QR
	- [x] HIS-3 Consulta del estado de una transacción
	- [x] HIS-4 Inclusión del nuevo campo en reportes de pago
	- [x] HIS-5 Filtro en el módulo de consulta de pagos, pagos y facturación
	- [x] HIS-6 Inclusión del campo “Número de Comprobante” en reportes QR consolidados enviados al BUSA

## 3. FASES DE PRUEBA


## 4. EVIDENCIA DE PRUEBAS


## 5. CONCLUSIONES

Los casos de prueba críticos fueron ejecutados con éxito. Se validó la emisión de facturas electrónicas, pago por los 3 medios, y el manejo de errores controlados.