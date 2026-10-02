# Casos de uso

## Diagrama original del equipo

![Casos de uso de JaveWheels](https://github.com/user-attachments/assets/1977eb2b-3ae9-4ecd-ac49-430f632a1b7d)

[Ver los casos de uso en tamaño original](https://github.com/user-attachments/assets/1977eb2b-3ae9-4ecd-ac49-430f632a1b7d).

El diagrama aportado organiza el sistema en **Gestión Usuarios**, **Gestión Conductor** y **Gestión Pasajero**. Usuario representa las capacidades comunes; Pasajero y Conductor especializan el uso de la misma cuenta.

Las relaciones «extends» representan acciones adicionales bajo una condición, como habilitar Buseta o cancelar una reserva. El diagrama describe el alcance deseado; el estado de implementación se consulta en [Estado y pendientes](https://github.com/Sarm-m/Jave-Wheels/wiki/Estado-y-pendientes).

## Vista de las funciones

~~~mermaid
flowchart TB
    U[Usuario] --> R[Registrarse]
    U --> L[Iniciar sesión]
    U --> P[Editar perfil]
    U --> M[Consultar mapa]
    U --> C[Conductor]
    U --> A[Pasajero]
    C --> CV[Publicar viaje]
    CV -. modalidad opcional .-> CB[Habilitar modo Buseta]
    C --> CA[Administrar viaje]
    CA --> CS[Aceptar o rechazar solicitudes]
    CA --> CE[Iniciar, cancelar o finalizar]
    C --> CC[Chatear con pasajeros]
    A --> AB[Consultar viajes programados]
    AB --> AF[Filtrar por localización o Buseta]
    A --> AG[Gestionar reserva]
    AG --> AS[Solicitar cupo]
    AG --> AD[Consultar datos del viaje]
    AG --> AV[Ver seguimiento y compartir]
    AG --> AX[Cancelar reserva]
    A --> AC[Chatear con conductores]
~~~

Esta vista facilita la lectura de las funciones; no afirma que estén conectadas a un backend.

## Gestión de usuarios

| Caso | Precondición | Flujo y resultado |
| --- | --- | --- |
| Registrarse | Usuario sin sesión. | Introducir datos y correo institucional, validar y continuar. El prototipo valida localmente. |
| Iniciar sesión | Datos de acceso disponibles. | Validar correo y contraseña, entrar a Inicio. No comprueba una cuenta en un servidor. |
| Editar perfil | Acceso a Perfil. | Modificar y confirmar datos; alcance local. |
| Agregar foto del carro | Edición y datos del vehículo. | Capacidad del diseño. No se verificó un flujo completo de carga y almacenamiento de foto del carro. |
| Consultar mapa | Inicio o detalle. | Mostrar contexto del recorrido mediante mapas ilustrativos. |

## Gestión del conductor

| Caso | Precondición | Resultado y condiciones |
| --- | --- | --- |
| Publicar viaje | Modo Conductor y vehículo. | Capturar recorrido, momento, aporte, vehículo y cupos. El avance local crea un Viaje en memoria y abre administración. |
| Habilitar modo Buseta | Formulario de publicación. | Activar modalidad y completar punto de recogida. |
| Administrar viaje | Recorrido identificado. | Consultar pasajeros y solicitudes del viaje elegido. |
| Aceptar solicitud | Solicitud existente y capacidad. | El avance local mueve al pasajero a confirmados y aumenta cupos ocupados. No acepta si está lleno. |
| Rechazar solicitud | Solicitud existente. | El avance local retira la petición sin cambiar confirmados ni cupos ocupados. |
| Iniciar viaje | Viaje publicado. | Abre viaje en curso; transición persistente y seguimiento real pendientes. |
| Cancelar viaje | Viaje administrable. | El diseño contempla cancelación y aviso a pasajeros. No se verificó una operación completa y sincronizada. |
| Finalizar viaje | Recorrido en curso. | Debe cerrar el recorrido y actualizar historial. Los resúmenes de ejemplo no implementan esa transición real. |
| Chatear con pasajeros | Pasajero asociado al contexto. | Abre una conversación local con respuestas simuladas. |

## Gestión del pasajero

| Caso | Precondición | Resultado y condiciones |
| --- | --- | --- |
| Consultar viajes programados | Ruta y momento. | Mostrar Wheels locales que cumplen la ventana temporal y los filtros. |
| Filtrar por localización | Resultados. | Compara nombres de zonas y distancia demostrativa; no utiliza GPS. |
| Filtrar por Buseta | Resultados. | Conserva opciones con la modalidad activada. |
| Solicitar cupo | Detalle de un Wheel. | Navega a Mis viajes; falta crear y enviar la solicitud del Wheel elegido. |
| Consultar datos del viaje | Wheel o reserva. | Revisar conductor, vehículo, aporte, cupos, horario y encuentro. |
| Seguir viaje en tiempo real | Reserva y vista de seguimiento. | Hay pantallas; falta GPS y sincronización real. |
| Compartir viaje | Reserva o vista Buseta. | Abre el selector Android con texto del viaje; no comparte ubicación en vivo. |
| Cancelar reserva | Reserva. | Aviso; falta actualizar estado y liberar cupo. |
| Chatear con conductores | Reserva. | Abre/reutiliza el chat del conductor con mensajes y respuestas locales. |

## Integración esperada

~~~mermaid
sequenceDiagram
    participant P as Pasajero
    participant S as Almacenamiento compartido pendiente
    participant C as Conductor
    C->>S: Publicar Wheel
    P->>S: Buscar y solicitar cupo
    S->>C: Presentar solicitud pendiente
    C->>S: Aceptar o rechazar
    S->>P: Actualizar reserva y disponibilidad
~~~

El almacenamiento compartido de esta secuencia todavía no existe en la versión revisada.

**Continuar:** [Modelo de datos](https://github.com/Sarm-m/Jave-Wheels/wiki/Modelo-de-datos) · [Estado y pendientes](https://github.com/Sarm-m/Jave-Wheels/wiki/Estado-y-pendientes).
