## 1. INTRODUCCIÓN

Este documento describe el Plan de Pruebas para el proyecto de la Pasarela de Pagos del Estado (PPE) y el Servicio de Emisión de Facturas Electrónicas (SEFE), con el objetivo de asegurar que las plataformas cumplan con los requisitos funcionales definidos. Las pruebas se llevarán a cabo para verificar la correcta integración con el sistema del Servicio de Impuestos Nacionales (SIN).

## 2. ALCANCE DE LAS PRUEBAS

Este plan de pruebas abarca las siguientes funcionalidades de la especificación funcional: Administrador de la PPE y el SUFE Módulo de pruebas y certificación Especificación PPE - SUFE N° 1

1. Adm-39 Habilitar los tipos de documento fiscales por flujo de emisión,
2. Adm-40 Reiniciar pruebas de integración,
3. Adm-41 Configurar la cantidad de pruebas por tipo de emisión,
4. Adm-42 Monitorear Pruebas Iniciales,
5. Adm-43 Confirmar la conclusión de Pruebas Iniciales,
6. Adm-44 Habilitar pruebas de certificación,
7. Adm-45 Monitorear Pruebas de Certificación,
8. Adm-46 Aprobar o rechazar Pruebas de Certificación,
9. Adm-47 Registrar respaldo de certificación por excepción,
10. Adm-48 Transferir certificación al ambiente de producción,
11. Adm-49 Validar enlaces de notificación de pago y facturación,
12. Adm-50 Asignar tipo de rol SOPORTE y CERTIFICADOR.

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

| N°  | Enlace                                      | Descripción                                     |
| :-: | ------------------------------------------- | ----------------------------------------------- |
|  1  | http://v3-ppe-adm.preprod.agetic.gob.bo/adm | PPE Administrador Frontend                      |
|  2  | http://v3-ppe.preprod.agetic.gob.bo/ppe     | PPE Administrador backend                       |
|  3  | http://v3-ppte.preprod.agetic.gob.bo/       | PPTE backend                                    |
|  4  | http://v3-sefe.preprod.agetic.gob.bo/       | SUFE microservicio backend                      |
|  5  | http://v3-fake-busa.preprod.agetic.gob.bo/  | Servicio BUSA Fake para la gteneración de gagos |
|  6  | http://v3-fake-soap.preprod.agetic.gob.bo/  | Servicio soap fake                              |

## 7. CASOS DE PRUEBA 

1. [[Adm-39]] Habilitar los tipos de documento fiscales por flujo de emisión,
2. [[Adm-40]] Reiniciar pruebas de integración,
3. [[Adm-41]] Configurar la cantidad de pruebas por tipo de emisión,
4. [[Adm-42]] Monitorear Pruebas Iniciales,
5. [[Adm-43]] Confirmar la conclusión de Pruebas Iniciales,
6. [[Adm-44]] Habilitar pruebas de certificación,
7. [[Adm-45]] Monitorear Pruebas de Certificación,
8. [[Adm-46]] Aprobar o rechazar Pruebas de Certificación,
9. [[Adm-47]] Registrar respaldo de certificación por excepción,
10. [[Adm-48]] Transferir certificación al ambiente de producción,
11. [[Adm-49]] Validar enlaces de notificación de pago y facturación,
12. [[Adm-50]] Asignar tipo de rol SOPORTE y CERTIFICADOR.

## 8. CONCLUSIONES

El presente plan establece las condiciones, criterios, herramientas y responsables para ejecutar el proceso de aseguramiento de calidad del sistema de pasarela de pagos del Estado. Se considera suficiente para garantizar la trazabilidad entre requerimientos, casos de prueba y evidencia de funcionamiento del sistema previo a su entrada en producción.