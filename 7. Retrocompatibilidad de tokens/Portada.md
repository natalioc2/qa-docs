## 1. INTRODUCCIÓN

Este documento describe el Plan de Pruebas para el proyecto de la Pasarela de Pagos del Estado (PPE) y el Servicio de Emisión de Facturas Electrónicas (SEFE), con el objetivo de asegurar que las plataformas cumplan con los requisitos funcionales definidos. Las pruebas se llevarán a cabo para verificar la correcta integración con el sistema del Servicio de Impuestos Nacionales (SIN).

## 2. ALCANCE DE LAS PRUEBAS

Este plan de pruebas abarca las siguientes funcionalidades de la especificación funcional: Especificación Funcional - Compatibilidad de tokens xcpt de la PPTEv1 a PPEv3

1. Adm-72 Compatibilidad token PPTEv1 xcpt en PPEv3,
2. Adm-73 Compatibilidad token PPTEv1 xcpt en PPTEv2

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

| N°  | Enlace                                    | Descripción                   |
| :-: | ----------------------------------------- | ----------------------------- |
|  1  | https://pasarela3-adm.demo.agetic.gob.bo  | PPEv3 Administrador Frontend  |
|  2  | https://adm-ppe.demo.agetic.gob.bo/adm    | PPEv2 Administrador Frontend  |
|  3  | https://demo-ppte.agetic.gob.bo/#/tramite | PPTEv1 Administrador Frondend |

## 7. CASOS DE PRUEBA 

1. [[Adm-72]] Compatibilidad token PPTEv1 xcpt en PPEv3,
2. [[Adm-73]] Compatibilidad token PPTEv1 xcpt en PPTEv2

## 8. CONCLUSIONES

El presente plan establece las condiciones, criterios, herramientas y responsables para ejecutar el proceso de aseguramiento de calidad del sistema de pasarela de pagos del Estado. Se considera suficiente para garantizar la trazabilidad entre requerimientos, casos de prueba y evidencia de funcionamiento del sistema previo a su entrada en producción.