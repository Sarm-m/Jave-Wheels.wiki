# JaveWheels

**Movilidad compartida para la comunidad javeriana.**

JaveWheels es una aplicación Android que permite consultar recorridos como **Pasajero** y ofrecerlos como **Conductor**, usando una misma cuenta. Un **Wheel** reúne origen, destino, fecha, hora, conductor, vehículo, cupos y aporte. El **Modo Buseta** agrega puntos de recogida e información de encuentro.

Esta wiki reúne el propósito del proyecto, los dos diagramas de diseño, los flujos de la aplicación y una guía para entender y ejecutar el código.

> **Alcance del prototipo:** la aplicación trabaja con datos de demostración y estado local. La validación de acceso, el chat y las vistas de seguimiento no equivalen a autenticación, mensajería o GPS conectados a un servicio real.

## Índice de la documentación

| Página | Qué explica |
| --- | --- |
| [Visión general](https://github.com/Sarm-m/Jave-Wheels/wiki/Vision-general) | Problema, objetivo, roles, vocabulario y alcance. |
| [Casos de uso](https://github.com/Sarm-m/Jave-Wheels/wiki/Casos-de-uso) | Diagrama original, actores, funciones, precondiciones y resultados. |
| [Modelo de datos](https://github.com/Sarm-m/Jave-Wheels/wiki/Modelo-de-datos) | Diagrama original, clases, atributos, relaciones y diferencias entre diseño y código. |
| [Arquitectura y navegación](https://github.com/Sarm-m/Jave-Wheels/wiki/Arquitectura-y-navegacion) | Organización del proyecto, estado, componentes y rutas. |
| [Guía de usuario](https://github.com/Sarm-m/Jave-Wheels/wiki/Guia-de-usuario) | Cómo recorrer la aplicación como pasajero y conductor. |
| [Instalación y pruebas](https://github.com/Sarm-m/Jave-Wheels/wiki/Instalacion-y-pruebas) | Herramientas, compilación, APK, pruebas y comprobaciones manuales. |
| [Estado y pendientes](https://github.com/Sarm-m/Jave-Wheels/wiki/Estado-y-pendientes) | Qué funciona localmente, qué está en desarrollo y qué requiere backend. |
| [Galería](https://github.com/Sarm-m/Jave-Wheels/wiki/Galeria) | Capturas del prototipo y explicación de cada pantalla. |
| [Equipo y contribución](https://github.com/Sarm-m/Jave-Wheels/wiki/Equipo-y-contribucion) | Reparto del equipo, coordinación y mantenimiento de la documentación. |

## Recorrido principal

~~~mermaid
flowchart LR
    A[Bienvenida y acceso] --> B[Inicio]
    B --> C[Modo Pasajero]
    B --> D[Modo Conductor]
    C --> E[Buscar ahora o programar]
    E --> F[Wheels disponibles y filtros]
    F --> G[Detalle del Wheel]
    G --> H[Mis viajes y reservas]
    D --> I[Registrar vehículo]
    I --> J[Consultar y publicar recorridos]
    J --> K[Administrar solicitudes]
~~~

## Cómo leer el estado del proyecto

La documentación se revisó el **2 de octubre de 2026**, usando el README, el documento de pendientes, los diagramas aportados por el equipo y la copia local del código, cuyo último commit consultado es **65e3c8c**. La copia local también contiene modificaciones sin commit en el flujo del conductor; se identifican como **avance local en desarrollo**.

El README y el documento de pendientes describen una etapa anterior de algunos módulos. [Estado y pendientes](https://github.com/Sarm-m/Jave-Wheels/wiki/Estado-y-pendientes) registra las diferencias para que una función de demostración no se confunda con una integración terminada. La wiki no publica los cambios del código de la aplicación.

## Fuentes del repositorio

- [README](https://github.com/Sarm-m/Jave-Wheels/blob/main/README.md).
- [Pendientes funcionales](https://github.com/Sarm-m/Jave-Wheels/blob/main/docs/Pendientes_Funcionales.md).
- [Código Android](https://github.com/Sarm-m/Jave-Wheels/tree/main/app/src/main/java/com/javeriana/javewheels).
- [Pruebas unitarias](https://github.com/Sarm-m/Jave-Wheels/tree/main/app/src/test/java/com/javeriana/javewheels).

**Para presentar el proyecto:** comenzar por [Visión general](https://github.com/Sarm-m/Jave-Wheels/wiki/Vision-general), seguir con [Casos de uso](https://github.com/Sarm-m/Jave-Wheels/wiki/Casos-de-uso) y [Modelo de datos](https://github.com/Sarm-m/Jave-Wheels/wiki/Modelo-de-datos), y cerrar con [Galería](https://github.com/Sarm-m/Jave-Wheels/wiki/Galeria) y [Estado y pendientes](https://github.com/Sarm-m/Jave-Wheels/wiki/Estado-y-pendientes).
