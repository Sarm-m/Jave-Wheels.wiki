# Guía de usuario

Esta guía explica el prototipo. Sus datos son locales y algunas acciones representan funciones futuras. [Estado y pendientes](https://github.com/Sarm-m/Jave-Wheels/wiki/Estado-y-pendientes) identifica las limitaciones de cada módulo.

## Acceso y perfil

1. Abrir la aplicación y recorrer la presentación inicial.
2. Elegir iniciar sesión o registrarse.
3. Usar correo con dominio **@javeriana.edu.co** y contraseña de al menos ocho caracteres con letras y números.
4. Superar las validaciones locales y entrar a Inicio.
5. Abrir Perfil para consultar o editar datos.

No se verifica la cuenta institucional contra un servidor. La recuperación de contraseña es demostrativa y no envía un código real.

## Buscar como pasajero

1. Mantener el rol Pasajero en Inicio.
2. Elegir **Ahora** o **Programar**.
3. Escribir origen y destino o elegir una ruta guardada.
4. En Programar, seleccionar fecha y hora futuras.
5. Confirmar, consultar Wheels disponibles y combinar filtros.
6. Abrir **Ver Wheel** y revisar conductor, vehículo, aporte, cupos y encuentro.

### Momento de búsqueda

Ahora toma la hora al confirmar; Programar usa el momento elegido y rechaza horarios pasados. Ambos consultan una ventana de **60 minutos desde la búsqueda, incluidos los extremos**. Puede cruzar medianoche conservando la fecha.

Confirmar guarda la búsqueda en Inicio. Atrás cancela el borrador sin sustituir la búsqueda anterior; al volver desde resultados se conserva el formulario. Una fecha sin datos demostrativos puede dejar la lista vacía.

### Filtros combinables

| Filtro | Comportamiento |
| --- | --- |
| Origen y destino | Compara zonas normalizadas, ignorando mayúsculas y acentos; Javeriana y Pontificia Universidad Javeriana son equivalentes. |
| Mi ubicación | Permite consultar distintos orígenes; no usa GPS. |
| Cercanía | Compara distanciaMetros del ejemplo con el máximo elegido. |
| Cupos | Exige la cantidad mínima elegida. |
| Aporte | Compara aportePesos con el máximo. |
| Horario | Antes de 8:00, de 8:00 a antes de 12:00, desde 12:00 o todas las horas. |
| Buseta | Conserva opciones con modoBuseta activado. |

Cada opción debe cumplir todos los filtros. Se conservan al volver del detalle y se restablecen sin modificar los datos.

## Reservas e historial

Solicitar cupo abre Mis viajes; todavía no crea una solicitud para el Wheel elegido.

**Mis viajes → Reservas** muestra ejemplos confirmados y pendientes. Una confirmada abre el detalle de ejemplo; una pendiente muestra un aviso. **Mis Wheels** presenta resúmenes de recorridos finalizados de demostración.

Desde la reserva se puede abrir el chat local del conductor, compartir el texto del viaje con Android y navegar al seguimiento visual. Cancelar reserva muestra un aviso y no libera cupos.

## Registrar vehículo y cambiar a conductor

1. Usar el selector de rol en Inicio, Mis viajes o Perfil.
2. Si falta vehículo, completar el registro del conductor.
3. Introducir placa, marca, modelo, año, color y cupos.
4. Confirmar y entrar al modo Conductor.
5. Consultar **Mis viajes → Programados / Finalizados** y abrir detalles.

La placa tiene tres letras y tres números, por ejemplo ABC123. El año se valida entre 1980 y el año siguiente. Los cupos deben ser mayores que cero. En edición, el celular requiere diez dígitos y empezar por 3.

## Publicar y administrar: avance local en desarrollo

La copia local permite completar origen, destino, fecha/hora futura, aporte mayor que cero, vehículo y cupos dentro de su capacidad. Buseta exige punto de recogida. Publicar crea el viaje en memoria y abre administración.

Administrar permite aceptar o rechazar una solicitud de prueba. Aceptar aumenta ocupación y agrega al pasajero a confirmados; con capacidad completa no acepta. Rechazar retira la solicitud sin cambiar confirmados ni ocupación. Las operaciones no llegan a otros dispositivos ni actualizan la colección de búsqueda del pasajero.

Iniciar viaje abre la pantalla correspondiente. Persistencia, cancelación, finalización y generación de historial desde acciones reales requieren integración.

## Mensajes y compartir

Mensajes tiene conversaciones locales y búsqueda por nombre o contenido. Reabrir el mismo conductor reutiliza el chat. Un texto vacío no se envía; un mensaje válido se agrega y produce una respuesta simulada después de una demora.

Compartir utiliza Android ACTION_SEND: abre las aplicaciones disponibles e incluye recorrido, fecha/hora, conductor, vehículo, recogida y aporte. No crea rastreo en vivo.

## Limitaciones prácticas

Cerrar sesión reinicia estados locales. Los datos modificados o recorridos creados no tienen persistencia completa. Un mapa, mensaje o cupo puede ser parte de un ejemplo.

**Continuar:** [Galería](https://github.com/Sarm-m/Jave-Wheels/wiki/Galeria) · [Instalación y pruebas](https://github.com/Sarm-m/Jave-Wheels/wiki/Instalacion-y-pruebas).
