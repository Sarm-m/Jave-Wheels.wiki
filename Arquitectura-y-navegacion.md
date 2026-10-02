# Arquitectura y navegación

## Organización del proyecto

JaveWheels utiliza Kotlin, una actividad Android y pantallas con Jetpack Compose y Material 3. Separa presentación, estado, navegación y modelos. El enfoque es cercano a MVVM, con ViewModels y StateFlow; no hay una capa de repositorios o backend conectada en la versión revisada.

~~~text
app/src/main/java/com/javeriana/javewheels/
├── MainActivity.kt
├── entities/       Modelos, datos locales, búsqueda y filtros
├── navigation/     Rutas y JWNavHost
├── viewmodels/     Estado y validaciones por módulo
└── ui/
    ├── components/ Componentes reutilizables
    ├── screens/    Bienvenida, acceso, principal, pasajero y conductor
    └── theme/      Colores, tipografía y tema
~~~

## Flujo de estado

~~~mermaid
flowchart LR
    E[Acción del usuario] --> U[Pantalla Compose]
    U --> V[Función del ViewModel]
    V --> S[MutableStateFlow]
    S --> R[StateFlow observado por la UI]
    R --> U
    D[Entidades y datos locales] --> V
    N[Rutas y JWNavHost] --> U
~~~

Los ViewModels exponen StateFlow de solo lectura y actualizan internamente MutableStateFlow. Las pantallas también usan remember y rememberSaveable para borradores y selecciones. Es estado de interfaz, no almacenamiento duradero ni garantía de recuperación al terminar el proceso.

## ViewModels

| Archivo | Responsabilidad |
| --- | --- |
| InicioViewModel | Rol compartido, registro del conductor, búsqueda y momento; en el avance local, publicación y solicitudes. |
| LoginViewModel | Validación local de correo y contraseña. |
| RegistroViewModel | Formulario y validaciones de registro. |
| RecuperarContrasenaViewModel | Flujo demostrativo de correo, código y restablecimiento. |
| VehiculoViewModel | Registro y edición de placa, marca, modelo, año, color, cupos y celular cuando corresponde. |
| PerfilViewModel | Estado y edición local del perfil. |
| ChatsViewModel | Lista, búsqueda, borrador, reutilización de chats y respuestas simuladas. |
| OnboardingViewModel | Estado de la presentación inicial. |

## Rutas y navegación

**Rutas.kt** define claves serializables de Navigation 3. **JWNavHost.kt** relaciona rutas con pantallas, administra retrocesos y comparte los ViewModels.

| Familia | Rutas |
| --- | --- |
| Bienvenida | Bienvenida, Carga. |
| Acceso | IniciarSesion, Registrarse, RecuperarContrasena, VerificarCodigo, RestablecerContrasena, Confirmacion. |
| Conductor | QuieresConducir(desdeRegistro), RegistrarVehiculo, ConductorCompletado, PublicarWheel, AdministrarWheel(viajeId), ViajeEnCurso. |
| Principal | Inicio, MisViajes, Mensajes, Perfil. |
| Búsqueda | BuscarAhora, ProgramarBusqueda, WheelsDisponibles(origen, destino, desdeMillis, programado), DetalleWheel(wheelId), RutasGuardadas. |
| Reservas e historial | DetalleReserva, ResumenWheel(wheelId), DetalleViajeConductor(viajeId). |
| Seguimiento | VerViajeEnVivo, VerViajeBuseta. |
| Edición y chat | EditarPerfil, EditarVehiculo, PerfilActualizado, VehiculoActualizado, DetalleChat(idChat). |

Un ID permite recuperar el Wheel, viaje o chat seleccionado. **DetalleReserva todavía no recibe ID** y utiliza la reserva confirmada de ejemplo; debe evolucionar para gestionar reservas reales.

## Barra inferior y rol

Las pestañas son **Inicio, Mis viajes, Mensajes y Perfil**. Los detalles de búsqueda conservan Inicio como contexto; reservas y viajes conservan Mis viajes; un chat corresponde a Mensajes; las ediciones pertenecen a Perfil.

El selector de rol reutiliza InicioViewModel. Al cambiar el rol, Mis viajes selecciona su primera pestaña: Reservas para pasajero o Programados para conductor. Crear estados de rol independientes en cada pantalla produciría inconsistencias.

## Componentes compartidos

| Componente | Propósito |
| --- | --- |
| MapaIlustrativo | Mapa visual con altura y marcador configurables. |
| SelectorRol | Alternar los modos de la cuenta. |
| BarraNavegacion y PantallaBaseLayout | Estructura común y navegación inferior. |
| Campos, botones, encabezados y tarjetas | Coherencia de formularios y datos. |
| LogoJaveWheels y AvatarUsuario | Gráficos e iconos dibujados con Compose. |
| CompartirViaje | Intent ACTION_SEND para compartir el texto del recorrido. |

Una ruta como VerViajeEnVivo expresa la función prevista; el nombre no prueba seguimiento GPS.

**Código:** [navigation](https://github.com/Sarm-m/Jave-Wheels/tree/main/app/src/main/java/com/javeriana/javewheels/navigation) · [viewmodels](https://github.com/Sarm-m/Jave-Wheels/tree/main/app/src/main/java/com/javeriana/javewheels/viewmodels) · [ui](https://github.com/Sarm-m/Jave-Wheels/tree/main/app/src/main/java/com/javeriana/javewheels/ui).
