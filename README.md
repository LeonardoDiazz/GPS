# GPS – Proyecto integrador Android

Aplicación Android desarrollada en **Kotlin con Jetpack Compose** como proyecto integrador de la UTEZ, trabajada en equipo. Integra mapas, ubicación, cámara y almacenamiento local.

## 🚀 Tecnologías

| Área | Herramientas |
| --- | --- |
| Lenguaje e interfaz | Kotlin, Jetpack Compose, Material 3 |
| Navegación y arquitectura | Navigation Compose, MVVM (ViewModel) |
| Mapas y ubicación | OSMDroid (OpenStreetMap), Maps Compose, Google Play Services Location |
| Cámara e imágenes | CameraX, Coil |
| Almacenamiento local | Room (con KSP) |
| Red | Retrofit y Gson |

## 🔐 Permisos

- Internet
- Ubicación precisa y aproximada
- Cámara (opcional)

## 📂 Estructura

Paquete `mx.edu.utez.gps`:

```
├── data/        modelos, base de datos y acceso a datos
├── ui/          pantallas con Jetpack Compose
├── viewmodel/   lógica de presentación
└── MainActivity.kt
```

## ⚙️ Cómo ejecutarlo

1. Clona el repositorio y ábrelo en **Android Studio**.
2. Espera a que Gradle sincronice las dependencias.
3. Ejecútalo en un emulador o dispositivo con **Android 8.0 (API 26)** o superior.

## 👥 Equipo

Proyecto trabajado en equipo; los colaboradores aparecen en la sección *Contributors* del repositorio.
