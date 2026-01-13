## 1. INTRODUCCIÓN

Este documento describe el Plan de Pruebas para el proyecto de la Pasarela de Pagos del Estado (PPE) y el Servicio de Emisión de Facturas Electrónicas (SEFE), con el objetivo de asegurar que las plataformas cumplan con los requisitos funcionales definidos. Las pruebas se llevarán a cabo para verificar la correcta integración con el sistema del Servicio de Impuestos Nacionales (SIN).

## 2. ALCANCE DE LAS PRUEBAS

Este plan de pruebas abarca las siguientes funcionalidades contenida en el documento: Rediseño del Administrador para concluir la integración con la PPTE Especificación Administrador PPE-SEFE N° 1

1. ADM-54 Cambio de modalidad de pago,
2. ADM-55 Gestión de cuentas bancarias,
3. ADM-56 Gestión de respuestas (notificaciones al sistema cliente),
4. ADM-57 Registro de trámites,
5. ADM-58 Gestión de respuestas (notificaciones al sistema cliente) para PPTE - CPT
6. ADM-59 Registro de trámites CPT legado,
7. ADM-60 Configuración de pagos por código QR,
8. ADM-61 Configuración de pagos por código tarjeta de crédito/débito,
9. ADM-62 Configuración para la facturación electrónica,
10. ADM-63 Gestión de Sucursales y puntos de venta,
11. ADM-64 Autorizar solicitud de aprobación,
12. ADM-65 Adición de filtros en el reporte de pagos,
13. ADM-66 Adición de filtros en el reporte de facturación,
14. ADM-67 Autenticación con ciudadanía digital,


## 3. ESTRATEGIA DE PRUEBA

**TIPOS DE PRUEBAS**

1. Funcionales,
2. Integración,
3. Regreción

## 4. HERRAMIENTAS UTILIZADAS

- **Herramientas**: Postman, DBaver (PostgreSQL). 
    
- **Gestión de pruebas**: Obsidian para evidencias.

## 5. CRITERIOS DE ENTRADA Y SALIDA

Entrada:

    Entorno QA disponible con integración PPE ↔ bancos ↔ SIN.
    Casos de prueba revisados y aprobados.
    CUFD vigente y sincronizado con entorno QA del SIN.
    Datos de prueba cargados (CPT válidos, tarjetas simuladas, contribuyentes).

Salida:

    100% de los casos ejecutados.
    Todos los errores críticos resueltos o documentados.
    Informe de ejecución y evidencias entregados.
    Validación de facturas electrónicas con estado PROCESADO por el SIN.

## 6.  AMBIENTES DE PRUEBAS

***Componente: TEST-CERT-PREPROD***

| N°  | Enlace                                           | Descripción                                     |
| :-: | ------------------------------------------------ | ----------------------------------------------- |
|  1  | http://v3-ppe-adm-cert.preprod.agetic.gob.bo/adm | PPE Administrador Frontend                      |
|  2  | http://v3-ppe-cert.preprod.agetic.gob.bo/ppe     | PPE Administrador backend                       |
|  3  | http://v3-ppte-cert.preprod.agetic.gob.bo/       | PPTE backend                                    |
|  4  | http://v3-sefe-cert.preprod.agetic.gob.bo/       | SUFE microservicio backend                      |
|  5  | http://v3-fake-busa-cert.preprod.agetic.gob.bo/  | Servicio BUSA Fake para la gteneración de gagos |
|  6  | http://v3-fake-soap-cert.preprod.agetic.gob.bo/  | Servicio soap fake                              |
***Componente: TEST-PREPROD***

| N°  | Enlace                                      | Descripción                                     |
| :-: | ------------------------------------------- | ----------------------------------------------- |
|  1  | http://v3-ppe-adm.preprod.agetic.gob.bo/adm | PPE Administrador Frontend                      |
|  2  | http://v3-ppe.preprod.agetic.gob.bo/ppe     | PPE Administrador backend                       |
|  3  | http://v3-ppte.preprod.agetic.gob.bo/       | PPTE backend                                    |
|  4  | http://v3-sefe.preprod.agetic.gob.bo/       | SUFE microservicio backend                      |
|  5  | http://v3-fake-busa.preprod.agetic.gob.bo/  | Servicio BUSA Fake para la gteneración de gagos |
|  6  | http://v3-fake-soap.preprod.agetic.gob.bo/  | Servicio soap fake                              |


## 7. CASOS DE PRUEBA 

1. [[ADM - 54]] Cambio de modalidad de pago,
2. [[ADM - 55]] Gestión de cuentas bancarias,
3. [[ADM - 56]] Gestión de respuestas (notificaciones al sistema cliente),
4. [[ADM - 57]] Registro de trámites,
5. [[ADM - 58]] Gestión de respuestas (notificaciones al sistema cliente) para PPTE - CPT
6. [[ADM - 59]] Registro de trámites CPT legado,
7. [[ADM - 60]] Configuración de pagos por código QR,
8. [[ADM - 61]] Configuración de pagos por código tarjeta de crédito/débito,
9. [[ADM - 62]] Configuración para la facturación electrónica,
10. [[ADM - 63]] Gestión de Sucursales y puntos de venta,
11. [[ADM - 64]] Autorizar solicitud de aprobación,
12. [[ADM - 65]] Adición de filtros en el reporte de pagos,
13. [[ADM - 66]] Adición de filtros en el reporte de facturación,
14. [[ADM - 67]] Autenticación con ciudadanía digital,

## 8. CONCLUSIONES

El presente plan establece las condiciones, criterios, herramientas y responsables para ejecutar el proceso de aseguramiento de calidad del sistema de pasarela de pagos del Estado. Se considera suficiente para garantizar la trazabilidad entre requerimientos, casos de prueba y evidencia de funcionamiento del sistema previo a su entrada en producción.