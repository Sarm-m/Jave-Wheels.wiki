# Estado y pendientes

**Revisión: 2 de octubre de 2026.** Fuentes: README, Pendientes_Funcionales.md, código local y diagramas. Último commit consultado: **65e3c8c**. La copia también tiene modificaciones locales sin commit en el flujo del conductor.

## Convenciones

- **Local:** comportamiento con estado/datos del dispositivo, sin conexión entre usuarios.
- **Simulado / visual:** pantalla o ejemplos para demostrar un flujo.
- **Avance local en desarrollo:** modificación sin commit; publicación y validación pendientes.
- **Pendiente de integración:** requiere servicios, almacenamiento o coordinación.

## Matriz funcional

| Función | Estado observado | Trabajo restante |
| --- | --- | --- |
| Bienvenida y navegación | Pantallas, rutas y barra inferior. | Mantener coherencia al integrar acciones. |
| Registro y acceso | Validaciones locales. | Autenticación real, sesión y recuperación. |
| Perfil y vehículo | Consulta/edición local y validaciones. | Persistencia, identidad y foto del carro. |
| Cambio de rol | Estado compartido; exige registro de vehículo al cambiar a Conductor. | Acordar cuándo exigir vehículo: cambio de rol o primera publicación. |
| Ahora / Programar | Ruta y ventana inclusiva de 60 minutos. | Consultar viajes reales. |
| Wheels y filtros | Filtra colección local por ruta, momento, distancia, cupos, aporte y Buseta. | Compatibilidad geográfica y disponibilidad real. |
| Rutas guardadas | Cuatro ejemplos rellenan búsqueda. | Gestión y persistencia de favoritos, si se incluyen. |
| Solicitar cupo | Navega a Mis viajes. | Crear solicitud por ID, evitar duplicados y asociar pasajero/Wheel. |
| Reservas | Ejemplos confirmados/pendientes; detalle sin ID. | Abrir cada reserva real y actualizar estado. |
| Cancelar reserva | Aviso sin modificación. | Confirmar, cambiar estado y liberar cupo. |
| Historial | Resúmenes de finalizados de ejemplo. | Derivarlo de transiciones reales. |
| Mensajes | Chat local, búsqueda y respuestas simuladas. | Transporte, persistencia, entrega y lectura. |
| Compartir | Selector Android con texto del viaje. | Rastreo o enlace en vivo, si se incluye en alcance. |
| Viaje en vivo / Buseta | Pantallas y navegación. | GPS, mapas, rutas y actualizaciones reales. |
| Publicar Wheel | Avance local: formulario y alta en memoria. | Publicar/validar código y conectar con búsqueda del pasajero. |
| Aceptar / rechazar | Avance local: cambia listas/cupos por viaje. | Solicitudes reales, persistencia, sincronización y concurrencia. |
| Iniciar viaje | Abre pantalla de viaje en curso. | Transición persistente ligada al ID del viaje. |
| Cancelar / finalizar viaje | Diseño previsto; flujo completo no verificado. | Estados, historial y aviso a pasajeros. |
| Notificaciones | Pendientes. | Avisos entre dispositivos. |

## Diferencias con el README

README y reparto funcional conservan descripciones anteriores de algunos módulos. En el código revisado, **Mensajes abre ListaChatsScreen y DetalleChatScreen** y **Compartir usa ACTION_SEND**. Siguen siendo funciones locales o textuales; no mensajería remota ni GPS.

La copia local también tiene avances de publicación y administración que el README marca como pendientes. Deben revisarse, probarse y publicarse antes de considerarlos versión distribuida. La wiki explica esta diferencia; no realizó commit ni push del código de la app.

## Prioridades propuestas para integrar

1. Definir IDs de usuario, vehículo, Wheel, reserva y chat, y almacenamiento compartido.
2. Crear solicitud Pendiente desde el Wheel elegido, evitar duplicados y llevarla al conductor.
3. Sincronizar aceptación, rechazo y cancelación con capacidad y reglas de concurrencia.
4. Enlazar iniciar/finalizar/cancelar al ID del viaje y generar historial real.
5. Integrar mapas, ubicación, mensajes y notificaciones según el alcance acordado.

Son propuestas de coordinación documental, no compromisos ni selección de proveedor de backend.

## Cuándo considerar una función integrada

Los dos roles deben observar el mismo dato; la acción debe conservarse en almacenamiento compartido, rechazar estados inválidos y contar con evidencia de pruebas. Una pantalla o aviso por sí solos no cumplen ese criterio.

**Fuente:** [Pendientes funcionales](https://github.com/Sarm-m/Jave-Wheels/blob/main/docs/Pendientes_Funcionales.md).
