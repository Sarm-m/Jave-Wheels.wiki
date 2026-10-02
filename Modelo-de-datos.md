# Modelo de datos

## Diagrama original y relación con el código

![Diagrama de clases de JaveWheels](https://github.com/user-attachments/assets/f6961248-fc0a-4fa7-9008-c7291406c980)

[Ver el diagrama de clases en tamaño original](https://github.com/user-attachments/assets/f6961248-fc0a-4fa7-9008-c7291406c980).

El diagrama aportado muestra **Usuario, Rol, Viaje, WheelPasajero, ReservaPasajero, Chat y Mensaje**. El código concentra esas entidades en [Modelos.kt](https://github.com/Sarm-m/Jave-Wheels/blob/main/app/src/main/java/com/javeriana/javewheels/entities/Modelos.kt).

Son estructuras Kotlin usadas por la interfaz y el estado local; **no constituyen un esquema de base de datos**. Las asociaciones del dibujo no crean referencias persistentes ni restricciones de integridad.

## Usuario y Rol

| Clase | Atributos | Interpretación |
| --- | --- | --- |
| Usuario | nombre, correo, celular: String. | Datos básicos del perfil. |
| Usuario | placa, marca, modelo, color: String?; anio, cupos: Int?. | Datos opcionales del vehículo. ? indica que pueden no existir. |
| Rol | PASAJERO, CONDUCTOR; titulo: String. | Enumeración del modo activo. |

Usuario no tiene una propiedad rol en el modelo revisado. El modo está en **InicioUiState.rol**, junto con **esConductorRegistrado**. La relación conceptual Usuario–Rol del dibujo debe leerse junto con ese estado.

## Viaje: perspectiva del conductor

El dibujo contiene origen, destino, fecha y hora como String; cuposOcupados y cuposTotales como Int; y estado como String.

El avance local añade **id, aporte, vehiculo, puntoRecogida, modoBuseta, pasajerosConfirmados y solicitudes**. Las listas contienen **PasajeroViaje**, con id, nombre y puntoRecogida. La propiedad **totalRecaudado** calcula aporte numérico multiplicado por cuposOcupados; es información de resumen y no procesa pagos.

La publicación local genera un ID y estado Programado. Aceptar una solicitud incrementa cuposOcupados y traslada al pasajero de solicitudes a confirmados. Falta persistir esos cambios y sincronizarlos.

## WheelPasajero: perspectiva del pasajero

| Grupo | Atributos | Uso |
| --- | --- | --- |
| Identidad | id: String; conductor: String. | Identificar la oferta y mostrar el conductor. |
| Recorrido | origen, destino, fecha, hora: String. | Ruta y momento presentados en pantalla. |
| Oferta | aporte: String; cuposDisponibles: Int; modoBuseta: Boolean; compatibilidad: String. | Condiciones, modalidad e información demostrativa. |
| Vehículo y valoración | vehiculo, calificacion: String. | Información del detalle. |
| Recogida | puntoRecogida, distancia, tiempoAPie, horaRecogida: String. | Encuentro y datos demostrativos a pie. |
| Filtros numéricos | distanciaMetros, aportePesos, salidaMinutos: Int. | Comparar distancia, aporte y franja horaria. |
| Momento absoluto | salidaMillis: Long. | Comparar fecha y hora completas en la ventana de búsqueda. |

Las etiquetas fecha, hora y aporte sirven para presentación. **salidaMillis** distingue días y permite cruzar medianoche; **aportePesos** y **distanciaMetros** evitan comparar etiquetas visuales. Una integración real debe mantener consistentes valores mostrados y numéricos.

## ReservaPasajero

| Atributo | Tipo | Significado |
| --- | --- | --- |
| wheel | WheelPasajero | Oferta relacionada. |
| estado | String | Estado como Pendiente o Confirmada en los ejemplos. |
| detalleRecogida | String | Explicación del encuentro. |

Cada reserva referencia un Wheel. El modelo todavía no incluye ID propio de reserva ni ID del pasajero. El dibujo muestra una asociación 1–1 con WheelPasajero, pero el código no impone una restricción que impida varias reservas sobre un Wheel. La cardinalidad definitiva debe acordarse al diseñar almacenamiento compartido.

## Chat y Mensaje

| Clase | Atributos | Comportamiento |
| --- | --- | --- |
| Chat | id: Int; nombreUsuario: String; mensajes: List<Mensaje>. | Conversación de la lista y el detalle. |
| Chat | ultimoMensaje: Mensaje?. | Propiedad calculada del último elemento; null cuando está vacío. |
| Mensaje | texto: String; esMio: Boolean. | Texto y orientación de la burbuja. |

El dibujo relaciona Usuario con chats y cada Chat con mensajes. El código utiliza el nombre del interlocutor y la colección local. Faltan participantes persistentes, remitente, destinatario, fecha y estados de entrega/lectura.

## Referencias estructurales del prototipo

~~~mermaid
classDiagram
    class Usuario {
        String nombre
        String correo
        String celular
    }
    class Rol {
        <<enumeration>>
        PASAJERO
        CONDUCTOR
        String titulo
    }
    class InicioUiState {
        Rol rol
        Boolean esConductorRegistrado
        List viajesPublicados
    }
    class Viaje {
        String origen
        String destino
        String fecha
        String hora
        Int cuposOcupados
        Int cuposTotales
        String estado
    }
    class WheelPasajero {
        String id
        String conductor
        Int cuposDisponibles
        Boolean modoBuseta
        Long salidaMillis
    }
    class ReservaPasajero {
        String estado
        String detalleRecogida
    }
    class Chat {
        Int id
        String nombreUsuario
    }
    class Mensaje {
        String texto
        Boolean esMio
    }
    InicioUiState --> Rol : modo activo
    InicioUiState --> Viaje : avance local
    ReservaPasajero --> WheelPasajero : wheel
    Chat "1" --> "0..*" Mensaje : mensajes
    Viaje .. WheelPasajero : vistas del recorrido
~~~

Esta vista resume referencias y perspectivas del código. Las tablas anteriores describen los atributos omitidos para conservar legibilidad.

## Asociaciones del dibujo

Usuario–Chat representa conversaciones del usuario; Chat–Mensaje representa su colección de mensajes. Usuario–Viaje y Usuario–WheelPasajero expresan participación y consulta de recorridos; Viaje–WheelPasajero relaciona las perspectivas de conductor y pasajero. En el código, Viaje y WheelPasajero son estructuras separadas: no existe sincronización automática entre ellas ni una referencia de objeto que convierta una en la otra.

## Apoyo a los modelos

- **RutaGuardada:** rellena origen y destino en Inicio.
- **PaginaCarga:** título, descripción e icono de la presentación.
- **FiltrosWheels.kt:** filtra por ruta, momento, distancia, cupos, aporte y Buseta.
- **MomentoBusqueda.kt:** calcula salidas y una ventana inclusiva de 60 minutos.
- **DatosQuemados.kt:** constantes y datos de demostración.

**Continuar:** [Arquitectura y navegación](https://github.com/Sarm-m/Jave-Wheels/wiki/Arquitectura-y-navegacion) · [Estado y pendientes](https://github.com/Sarm-m/Jave-Wheels/wiki/Estado-y-pendientes).
