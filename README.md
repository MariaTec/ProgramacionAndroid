# Programación Android con Kotlin

Prácticas de la materia de programación móvil: siete proyectos de Android Studio escritos en **Kotlin**, desde los fundamentos del lenguaje hasta las primeras pantallas con XML y con Jetpack Compose.

## Proyectos

| Proyecto | Tipo | Qué hace |
|---|---|---|
| [`miHolaMundoAndroid`](miHolaMundoAndroid) | Kotlin en consola | Fundamentos del lenguaje (variables, *string templates*, números, constantes, nulos, listas, `when`, funciones con retorno, `data class` e interfaces) y un **gestor de contactos** por menú: agregar, listar y buscar por nombre. |
| [`IntroduccionKT2`](IntroduccionKT2) | Android (Views) | Proyecto base de introducción a Kotlin en Android. |
| [`MiPrimeraAppVisualKT`](MiPrimeraAppVisualKT) | Android (XML + Views) | Primera app con interfaz: un `TextView` "Hola Mundo!" y un botón que cambia el texto a "¡Funciona!". |
| [`MiPrimerAndroid01`](MiPrimerAndroid01) | Android (XML + Views) | Navegación entre cuatro interfaces dentro de una sola Activity, mostrando y ocultando `LinearLayout` con botones. |
| [`MiPrimeraAppVisual`](MiPrimeraAppVisual) | Android (Jetpack Compose) | Primera app con Compose: un `Greeting` con tema propio y vista previa. |
| [`MyApplication`](MyApplication) | Android (Jetpack Compose) | App en Compose con tema propio; inicio de la clase `MisContactos`. |
| [`MisContactos`](MisContactos) | Android (Views) | Proyecto base para llevar el gestor de contactos a una app Android. |

## Temas que se practican

- **Kotlin básico:** `val` y `var`, tipos numéricos, constantes (`const val`), seguridad ante nulos (`?`, `?:`), listas mutables e inmutables.
- **Control de flujo:** `when`, ciclos y menús en consola con `readln()`.
- **Programación orientada a objetos:** `data class`, interfaces (`SafeInfo`) y sobrescritura de métodos.
- **Interfaces con XML:** `LinearLayout`, `TextView`, `Button`, `EditText`, `findViewById` y `setOnClickListener`.
- **Jetpack Compose:** funciones `@Composable`, `Scaffold`, temas (`Color`, `Theme`, `Type`) y `@Preview`.

## Requisitos

- Android Studio (versión reciente)
- JDK 11 o superior
- SDK mínimo: Android 7.0 (API 24)

## Cómo abrir un proyecto

Clona el repositorio:

```bash
git clone https://github.com/MariaTec/ProgramacionAndroid.git
```

1. En Android Studio elige **File → Open** y selecciona **la carpeta de un proyecto** (por ejemplo `MiPrimeraAppVisualKT`), no la raíz del repositorio.
2. Espera a que Gradle sincronice y ejecuta la app en un emulador o en tu teléfono.

Para el gestor de contactos en consola, abre `miHolaMundoAndroid/app/src/main/java/com/example/miholamundoandroid/MisContacto.kt` y ejecuta la función `main()`.

## Autora

**MariaTec** · [github.com/MariaTec](https://github.com/MariaTec)
