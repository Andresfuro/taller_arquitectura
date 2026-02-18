# Taller Arquitectura - Tramites y Burocracia
## El Dolor
"Tengo problemas para realizar trámites bancarios porque se me hace muy tedioso esperar mucho solo para un documento o firma."

![alt text](image.png)
**Resultados de Sonda:** El 40% de los encuestados indicaron que pierden más tiempo en Trámites y Burocracia (filas, llenar formularios a mano, fotocopias, etc.), convirtiéndose en el principal problema identificado.

**Frecuencia:** 4/5 (Problema recurrente)

[Enlace al formulario](https://forms.gle/DC8aavWvxirKs8Ek7)
## Historia de Usuario
**Como** cliente bancario con poco tiempo,
**quiero** solicitar y gestionar mis trámites bancarios de forma digital sin tener que esperar largas filas,
**para** ahorrar tiempo y evitar desplazamientos innecesarios al banco.
## Criterios de Aceptación
-  El trámite solo se procesa si el usuario está autenticado correctamente.
-  El sistema debe permitir solicitar documentos bancarios (certificados, extractos, cartas, etc.) de forma digital.
-  El usuario debe poder firmar documentos electrónicamente sin acudir a la sucursal.
-  El sistema debe mostrar el estado del trámite:
    - **Pendiente**
    - **En proceso**
    - **Aprobado**
    - **Rechazado**
-  El usuario debe recibir una notificación cuando el trámite esté finalizado.
-  El documento generado debe poder descargarse en formato PDF.
## Requisitos Funcionales
###  RF-01 (Autenticación)
El sistema debe validar la identidad del usuario mediante login seguro (usuario y contraseña, OTP o biometría).

###  RF-02 (Solicitud de Trámite)
El sistema debe permitir registrar solicitudes de trámites bancarios seleccionando el tipo de documento requerido.

###  RF-03 (Firma Electrónica)
El sistema debe validar y registrar una firma electrónica certificada.

###  RF-04 (Gestión de Estados)
El sistema debe permitir cambiar el estado del trámite:
- Pendiente
- En revisión
- Aprobado
- Rechazado

###  RF-05 (Notificaciones)
El sistema debe enviar notificaciones por correo electrónico o aplicación móvil cuando el estado del trámite cambie.

###  RF-06 (Generación de Documentos)
El sistema debe generar y almacenar el documento final en formato PDF listo para descarga.

###  RF-07 (Historial)
El sistema debe permitir consultar el historial de trámites realizados.