# Equipo y contribución

## Reparto documentado

Procede de **docs/Pendientes_Funcionales.md**. Debe ajustarse cuando el equipo acuerde cambios.

| Integrante | Área |
| --- | --- |
| Sebas | Ahora/Programar, Wheels y filtros, detalles del pasajero, reservas, historial y rutas guardadas. |
| Karol | Viaje en vivo, publicación, administración de solicitudes/Wheels y viaje en curso. |
| Diego | Mensajes, Chat, Perfil y registro/edición de vehículo. |
| Andrés | Autenticación e Inicio en ambos roles. |

La autoría de todos los avances locales no se confirmó en esta revisión; el reparto no atribuye automáticamente cambios a una persona.

## Coordinación entre módulos

- Inicio/publicación: acordar cuándo se exige el vehículo y mantener un rol compartido.
- Vehículo/detalle: acordar campos, identificador y foto recibidos por el pasajero.
- Solicitud/administración: transmitir IDs y mantener coherentes reserva, solicitud y cupos.
- Reserva/chat: abrir al interlocutor correcto y reutilizar conversación.
- Reserva/seguimiento: asociar la vista al viaje seleccionado, evitando un ejemplo global.
- Finalización/historial: generar resúmenes del mismo recorrido finalizado.

## Trabajo en el repositorio

1. Revisar código y responsabilidades antes de editar un módulo.
2. Acordar parámetros y callbacks de pantallas y pasar IDs de entidades seleccionadas.
3. Reutilizar componentes y estado compartido.
4. Ejecutar verificaciones pertinentes de [Instalación y pruebas](https://github.com/Sarm-m/Jave-Wheels/wiki/Instalacion-y-pruebas).
5. Describir comportamiento cambiado y límites de la implementación.
6. Actualizar README, pendientes y wiki cuando cambie el alcance real.

Es una guía de coordinación, no una política de ramas o revisiones que el repositorio no haya definido.

## Mantener la wiki

- Usar [Inicio de la wiki](https://github.com/Sarm-m/Jave-Wheels/wiki/Home) como índice y conservar enlaces entre páginas.
- Actualizar [Estado y pendientes](https://github.com/Sarm-m/Jave-Wheels/wiki/Estado-y-pendientes) cuando se conecte una acción a datos reales.
- Mantener [Modelo de datos](https://github.com/Sarm-m/Jave-Wheels/wiki/Modelo-de-datos) consistente con entidades e IDs.
- Identificar la versión de las capturas y no usar una imagen antigua como evidencia de un avance nuevo.
- Registrar fecha, comando y resultado al documentar pruebas.
- Revisar diferencias entre diseño, README y código.

La wiki tiene su repositorio de documentación de GitHub. Sus cambios no modifican automáticamente Kotlin, pruebas o README de la aplicación.

**Fuentes:** [README](https://github.com/Sarm-m/Jave-Wheels/blob/main/README.md) · [Pendientes funcionales](https://github.com/Sarm-m/Jave-Wheels/blob/main/docs/Pendientes_Funcionales.md).
