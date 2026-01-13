## 1. Funcionalidad a Probar

**Acceso al sistema sin Ciudadanía Digital (CD)**

*Como usuario del módulo Administrador de la PPE,
Quiero poder acceder al sistema mediante un mecanismo alternativo de autenticación cuando el servicio de Ciudadanía Digital no esté disponible,
Para continuar realizando las operaciones sin interrumpir la gestión institucional.*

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

El sistema debe verificar que el acceso a la PPEv3 se realice mediante un método alternativo de autenticación cuando el servicio de Ciudadanía Digital no se encuentre disponible, garantizando la continuidad del acceso y la operatividad del sistema.

## 4. Evidencia
### Interfaz de inicio

<img src="Pasted image 20251106101422.png" width="550"/>

### Inicio de sesión alternativo sin CD

<img src="Pasted image 20251106101508.png" width="550"/>
