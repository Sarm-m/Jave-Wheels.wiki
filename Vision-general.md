# Visión general

## Contexto y propósito

JaveWheels propone una experiencia de movilidad compartida para la comunidad javeriana: una persona ofrece cupos en su recorrido y otra consulta opciones compatibles con su origen, destino y horario. La aplicación reúne la información del viaje, el vehículo, el aporte y el punto de encuentro.

El prototipo permite explorar esa experiencia mediante pantallas Android, validaciones, búsquedas sobre datos locales y navegación entre módulos. El intercambio real entre usuarios depende de integraciones pendientes.

## Roles de una misma cuenta

| Rol | Responsabilidad |
| --- | --- |
| Usuario | Registrarse, iniciar sesión, consultar su perfil y acceder a la navegación común. |
| Pasajero | Buscar Wheels, filtrar opciones, revisar conductor y recogida, consultar reservas e historial. |
| Conductor | Registrar vehículo, consultar recorridos y gestionar la oferta de cupos. |

El rol se comparte entre Inicio, Mis viajes y Perfil. Actualmente, intentar cambiar a Conductor sin vehículo abre su registro. El equipo debe coordinar esa regla con la propuesta de solicitar el vehículo al publicar el primer Wheel.

## Vocabulario

| Concepto | Significado |
| --- | --- |
| Wheel | Oferta de recorrido con conductor, horario, vehículo, cupos y aporte. |
| Viaje | Vista y datos de un recorrido desde el lado del conductor. |
| Reserva | Relación del pasajero con un Wheel, con estado y detalle de recogida. |
| Solicitud | Petición de cupo que espera respuesta del conductor. |
| Aporte | Valor informativo por pasajero en pesos colombianos; no hay cobro electrónico integrado. |
| Modo Buseta | Modalidad que presenta recogidas en puntos intermedios e información de encuentro. |
| Ruta guardada | Par de origen y destino que rellena una búsqueda. |
| Compatibilidad | Información demostrativa presentada al comparar un viaje. |

## Modo Buseta

El diseño permite habilitar esta modalidad al publicar. El pasajero puede filtrar los Wheels que la ofrecen y consultar punto de recogida, distancia, tiempo a pie y hora estimada.

Actualmente esos datos son demostrativos. Los mapas no calculan rutas ni consultan GPS y la compatibilidad no proviene de un cálculo geográfico real. Los valores numéricos de distancia sí se usan para filtrar la colección local.

## Alcance actual y objetivo

Se puede recorrer bienvenida y acceso, cambiar de rol, registrar o editar datos de vehículo, buscar por ruta y momento, consultar detalles e historial y usar conversaciones simuladas. El flujo del conductor tiene avances locales de publicación y aceptación/rechazo de solicitudes.

La integración debe lograr que un Wheel publicado aparezca en la búsqueda del pasajero, que una solicitud llegue al conductor y que cupos, aceptación, rechazo y cancelación se reflejen para ambos. Cuentas reales, almacenamiento compartido, ubicación y notificaciones todavía requieren trabajo. Una reserva visible no demuestra que otra persona haya recibido una solicitud.

**Continuar:** [Casos de uso](https://github.com/Sarm-m/Jave-Wheels/wiki/Casos-de-uso) · [Guía de usuario](https://github.com/Sarm-m/Jave-Wheels/wiki/Guia-de-usuario) · [Estado y pendientes](https://github.com/Sarm-m/Jave-Wheels/wiki/Estado-y-pendientes).
