# Instalación y pruebas

## Herramientas y versiones

| Elemento | Configuración revisada |
| --- | --- |
| Plataforma | Android con Kotlin y Compose. |
| SDK de compilación / destino | 37 / 37. |
| Android mínimo | API 24. |
| Gradle Wrapper | 9.5.0. |
| Android Gradle Plugin | 9.3.2. |
| Kotlin | 2.4.10. |
| Compose BOM | 2026.08.00. |
| Material 3 | 1.4.0. |
| Navigation 3 | 1.1.6. |
| Paquete | com.javeriana.javewheels. |

Las versiones están en [libs.versions.toml](https://github.com/Sarm-m/Jave-Wheels/blob/main/gradle/libs.versions.toml) y [app/build.gradle.kts](https://github.com/Sarm-m/Jave-Wheels/blob/main/app/build.gradle.kts). Usar el Wrapper incluido.

El README registra compilación con **JDK 25**. La compatibilidad del código Java está en **Java 11**, que no es lo mismo que el JDK que ejecuta Gradle. Configurar el SDK y el JDK adecuados en Android Studio.

## Abrir y ejecutar

1. Clonar o descargar el repositorio con una cuenta que tenga acceso.
2. Abrir la carpeta raíz en Android Studio.
3. Instalar Android SDK 37 y sincronizar Gradle.
4. Configurar el SDK local: local.properties contiene una ruta específica del equipo.
5. Crear un emulador o conectar un dispositivo con API 24 o superior.
6. Seleccionar app y ejecutar.

El prototipo utiliza datos locales y no requiere credenciales de un backend para recorrer pantallas.

## Compilar en Windows

Desde la raíz del repositorio:

~~~powershell
.\gradlew.bat :app:assembleDebug
~~~

APK generado:

~~~text
app/build/outputs/apk/debug/app-debug.apk
~~~

## Pruebas y análisis

~~~powershell
.\gradlew.bat :app:testDebugUnitTest
.\gradlew.bat :app:lintDebug
~~~

Estos comandos verifican la copia que se ejecuta. **Crear esta wiki no incluyó una nueva compilación ni una nueva ejecución de pruebas.**

## Pruebas presentes

| Archivo | Casos encontrados | Cobertura |
| --- | --- | --- |
| MomentoBusquedaTest | 3 | Límites temporales, cruce de medianoche y combinación con filtros. |
| FiltrosWheelsTest | 6 | Alias y rutas, distancia/aporte/cupos, franjas, Buseta y restablecimiento sin alterar datos. |
| ChatsViewModelTest | 3 | Crear/reutilizar el chat y conservar conversaciones. |
| ViajesConductorTest | 6; archivo local sin commit al revisar | Publicación, aceptación, capacidad, rechazo, recaudo y reinicio de sesión. |

Se encontraron **18 casos en la copia local**. Su existencia no afirma ejecución ni aprobación en esta revisión. Las nueve pruebas mencionadas en el README corresponden a búsqueda y filtros.

## Validación histórica del README

El README informa **BUILD SUCCESSFUL el 1 de octubre de 2026** y comprobación en emulador de búsqueda, roles, pestañas, detalles y retrocesos. También registra lintDebug sin resultado, al detenerse durante el análisis. Es evidencia histórica, no certificación de cambios locales posteriores.

## Comprobación manual

- Acceso: campos vacíos, correo inválido y contraseña inválida muestran errores.
- Roles: sin vehículo, Conductor dirige al registro; Inicio, Mis viajes y Perfil comparten el rol.
- Búsqueda: Ahora/Programar respetan el momento, rechazan horarios pasados y muestran vacío cuando corresponde.
- Filtros: combinar, volver del detalle y restablecer sin alterar los datos originales.
- Detalles: abrir distintos Wheels por ID y comprobar datos y recogida.
- Reservas: distinguir pendiente/confirmada y reconocer el detalle global de ejemplo.
- Chat: reutilizar interlocutor y reconocer respuestas simuladas.
- Compartir: comprobar selector Android y texto del recorrido.
- Conductor local: publicar, aceptar, impedir sobrecapacidad y rechazar sin alterar confirmados.
- Navegación: revisar Atrás y pestaña inferior según el flujo.

## Problemas habituales

| Situación | Revisión |
| --- | --- |
| SDK no encontrado | Configuración Android Studio y ruta local. |
| No hay Wheels | Fecha/hora, ventana de 60 minutos, ruta y filtros. |
| Cambios perdidos | Falta persistencia completa. |
| Mapa sin movimiento | Es ilustrativo, sin GPS. |
| Otro teléfono no ve una publicación | Falta almacenamiento compartido y sincronización. |

**Continuar:** [Estado y pendientes](https://github.com/Sarm-m/Jave-Wheels/wiki/Estado-y-pendientes) · [Equipo y contribución](https://github.com/Sarm-m/Jave-Wheels/wiki/Equipo-y-contribucion).
