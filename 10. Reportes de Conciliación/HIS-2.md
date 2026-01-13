## 1. Funcionalidad a Probar

**Gestión de variables de pago para la PPTE**

*Como usuario con rol ADMINISTRADOR o SOPORTE,
Quiero crear, configurar y monitorear tareas programadas dentro del sistema,
Para automatizar procesos operativos.*

## 2. Datos de Prueba

| N°  | Dato           | Nombre                                                                       |
| :-: | -------------- | ---------------------------------------------------------------------------- |
|  1  | Entidad        | Agencia de Gobierno Electrónico de Tecnologías de Información y Comunicación |
|  2  | Sistema        | agetic-client02 / agetic-client04                                            |
|  3  | Rol            | ADMINISTRADOR / SOPORTE                                                      |
|  4  | Componente     | CERT-PREPROD                                                                 |
|  5  | Ambiente       | https://ppe-v3-adm.preprod.agetic.gob.bo/adm                                 |
|  6  | Tramite        | Pago de titulaciones                                                         |
|  7  | Método de pago | CPT / QR                                                                     |
| 87  | Token          | <token_ltramite>                                                             |
## 3. Prueba Funcional

Verifica que las tareas programadas y constantes, estén disponibles en el menú Seguridad->Variables de pago y factura.

| N°  | Tipo             | Nombre de la clave         | Valor Inicial | Descripción                                                                                        |
| :-: | ---------------- | -------------------------- | ------------- | -------------------------------------------------------------------------------------------------- |
|  1  | Tarea Programada | CRON_FERIADOS              | 0 6 * * 0-6   | sincroniza feriados con un servicio                                                                |
|  2  | Tarea Programada | CRON_CADUCAR_CPTS          | 30 0 * * 0-6  | marca los cpts como caducos cuando expira su vigencia                                              |
|  3  | Tarea Programada | CRON_NOTIFICAR_FALLIDOS    | */15 * * * *  | re-envía notificaciones fallidas de pagos cpt                                                      |
|  4  | Tarea Programada | CRON_ENVIAR_REPORTE_DIARIO | 59 23 * * 0-6 | envío de reportes de conciliación pagos cpt                                                        |
|  5  | Constante        | REINTENTOS_NOTIFICACION    | 5             | cantidad de intentos para notificar un pago cpt antes de marcar la notificación con estado FALLIDO |

## 4. Evidencia
### Tareas programadas PPTE

<img src="Pasted image 20251106101422.png" width="550"/>

### Constantes PPTE

<img src="Pasted image 20251106101508.png" width="550"/>
