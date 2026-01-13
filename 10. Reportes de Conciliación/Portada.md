## 1. INTRODUCCIÓN

Este documento describe el Plan de Pruebas para el proyecto de la Pasarela de Pagos del Estado (PPE) y el Servicio de Emisión de Facturas Electrónicas (SEFE), con el objetivo de asegurar que las plataformas cumplan con los requisitos funcionales definidos. Las pruebas se llevarán a cabo para verificar la correcta generación de los reportes de conciliación de los canales de pagos por QR y CPT .

## 2. ALCANCE DE LAS PRUEBAS

Este plan de pruebas abarca las siguientes funcionalidades de la especificación funcional: Reportes de Conciliación de pagos QR y CPT Especificación PPE - SEFE N° 04/25

1. HIS-1 Conciliación de reportes de pagos QR y CPT
2. HIS-2 Gestión de variables de pago la PPTE,
3. HIS-3 Acceso al sistema sin Ciudadanía Digital (CD)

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
    Validación de reportes de pagos por QR y CPT.

## 6.  AMBIENTES DE PRUEBAS

| N°  | Enlace                                           | Descripción                                     |
| :-: | ------------------------------------------------ | ----------------------------------------------- |
|  1  | http://v3-ppe-adm-cert.preprod.agetic.gob.bo/adm | PPE Administrador Frontend                      |
|  2  | http://v3-ppe-cert.preprod.agetic.gob.bo/ppe     | PPE Administrador backend                       |
|  3  | http://v3-ppte-cert.preprod.agetic.gob.bo/       | PPTE backend                                    |
|  4  | http://v3-sefe-cert.preprod.agetic.gob.bo/       | SUFE microservicio backend                      |
|  5  | http://v3-fake-busa-cert.preprod.agetic.gob.bo/  | Servicio BUSA Fake para la gteneración de gagos |
|  6  | http://v3-fake-soap-cert.preprod.agetic.gob.bo/  | Servicio soap fake                              |

## 7. CASOS DE PRUEBA 

1. [[HIS-1]] Conciliación de reportes de pagos QR y CPT
2. [[HIS-2]] Gestión de variables de pago la PPTE,
3. [[HIS-3]] Acceso al sistema sin Ciudadanía Digital (CD)
## 8. CONCLUSIONES

El presente plan establece las condiciones, criterios, herramientas y responsables para ejecutar el proceso de aseguramiento de calidad del sistema de pasarela de pagos del Estado. Se considera suficiente para garantizar la trazabilidad entre requerimientos, casos de prueba y evidencia de funcionamiento del sistema previo a su entrada en producción.