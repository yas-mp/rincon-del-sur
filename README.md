# Tienda Retail Sur (Rincón del Sur)

Aplicación móvil Android desarrollada en **Kotlin** y **Jetpack Compose** bajo arquitectura **MVVM**, diseñada para la **segmentación de flujo de clientes a la salida**, control de accesos y administración de personal en **Tienda Departamental Rincón Sur** (DSY1105).

---

## Características Principales

1. **Control de Acceso Basado en Roles (4 Perfiles):**
   - **Jefa de Tienda (`P-01`):** Dashboard gerencial con KPIs globales (*Total Visitas*, *Observadores En Terreno*), porcentaje de segmentación *Tránsito (Pasillo)* vs. *Clientes / Visita*, gráfico de flujo por horario e historial reciente de conteos.
   - **Subgerente (`P-02`):** Panel de administración (`AjustesAdminScreen`) para registrar, buscar, filtrar, editar y habilitar/deshabilitar colaboradores; aprobar o rechazar solicitudes de cambio de correo; crear, modificar o bloquear puntos de acceso de la tienda; y definir la meta mensual de conversión.
   - **Supervisor (`P-03`):** Vista de *Supervisión en Terreno* con seguimiento de sesiones del día, aforo contado e historial de conteos por observador.
   - **Observador (`P-04`):** Selección de puertas habilitadas y registro de conteo de aforo en vivo a la salida de la tienda.

2. **Conteo a la Salida con Validación de Boleta (CameraX + ML Kit):**
   - Selección obligatoria de **Rango Etario Estimado** (`18–25`, `26–40`, `41–60`, `61+`) y **Tipo de Compañía** (`Solo`, `Pareja`, `Con niños`, `Grupo`) antes de registrar cada salida.
   - **Escanear Boleta (Validar Cliente):** Lectura en vivo de códigos de barras o QR mediante **CameraX** y **ML Kit Barcode Scanning**, validando el formato `RDS-BOL-2026-XXXXXX` y bloqueando boletas duplicadas en la sesión.
   - **Sin Boleta (Sumar a Tránsito):** Clasificación directa como transeúnte (también ante códigos con formato inválido), enviando los conteos por puerta y bloque horario (`HH:00`) al backend.

3. **Autenticación, Primer Ingreso y Recuperación de Cuenta:**
   - Inicio de sesión por correo o RUT con bloqueo automático para cuentas inactivas y persistencia de sesión mediante `GestorSesion` (`SharedPreferences`).
   - Flujo obligatorio de **Primer Ingreso** para definir contraseña personal segura y pregunta de seguridad.
   - **Recuperación de contraseña** mediante pregunta de seguridad o envío de clave temporal al correo registrado.

4. **Integración con Microservicios REST (Retrofit):**
   - Consumo de endpoints para usuarios, roles, solicitudes de cambio de correo, avatares multipart, accesos y conteos/gráficos a través de `RetrofitClient` y repositorios dedicados.

5. **Perfil de Usuario con Cámara, Galería y Seguridad:**
   - Visualización de datos del colaborador (nombre, cargo, correo y turno).
   - Actualización de fotografía de perfil desde cámara o galería con corrección de orientación EXIF (`ExifInterface`) y permisos en tiempo real (`CAMERA`, `READ_MEDIA_IMAGES` / `READ_EXTERNAL_STORAGE`).
   - Cambio de contraseña y envío de solicitudes de cambio de correo para aprobación del Subgerente.

6. **Navegación y Diseño Material 3:**
   - Navegación declarativa con **Jetpack Navigation Compose** y menú lateral dinámico según rol (`ScaffoldMenuPorRol`).
   - Soporte para **Modo Claro** y **Modo Oscuro** con Material Design 3.

---

## Arquitectura del Proyecto (MVVM)

```text
com.example.tiendaretailsur/
├── MainActivity.kt
├── data/
│   ├── remote/                   # Interfaces Retrofit y DTOs (Usuarios, Roles, Accesos, Conteos, Avatar)
│   ├── AccesoRepository.kt
│   ├── AvatarRepository.kt
│   ├── ConteoRepository.kt
│   ├── ConvertidorImagen.kt
│   ├── GestorSesion.kt           # Persistencia local de sesión (SharedPreferences)
│   ├── RolRepository.kt
│   └── UsuarioRepository.kt
├── model/                        # Modelos de dominio, roles y UiStates
├── navigation/
│   ├── NavegacionApp.kt          # Grafo de navegación (NavHost) y enrutamiento por rol
│   └── Ruta.kt
├── permisos/
│   └── Permisos.kt               # Gestión de permisos en tiempo real (Cámara y Galería)
├── ui/
│   ├── components/               # Componentes reutilizables (ScaffoldMenuPorRol, AvatarCircular, etc.)
│   ├── screens/                  # Login, PrimerIngreso, RecuperarContrasena, MenuPrincipal,
│   │                             # FormularioConteo, AdminDashboard, AjustesAdmin, FormularioRegistro, Perfil
│   ├── styles/                   # Estilos de botones, campos y tarjetas
│   └── theme/                    # Tema, colores, tipografía y dimensiones (Material 3)
└── viewmodel/                    # ViewModels y StateFlow por pantalla
```

---

## Tecnologías y Librerías Utilizadas

- **Kotlin** & **Jetpack Compose** (Material 3 + `material-icons-extended`).
- **Jetpack Navigation Compose** (gestión de rutas y navegación por rol).
- **ViewModel & StateFlow** (`lifecycle-viewmodel-compose`, `lifecycle-runtime-compose`).
- **Retrofit 3** & **Gson Converter** (integración con API REST).
- **CameraX** (`camera-core`, `camera-camera2`, `camera-lifecycle`, `camera-view`) & **ML Kit Barcode Scanning** (escaneo de boletas en vivo).
- **Coil 3** & **AndroidX ExifInterface** (manejo de imágenes y orientación).

---

## Requisitos y Ejecución

1. Clonar o abrir el proyecto en **Android Studio**.
2. Verificar la URL del gateway backend en `data/remote/RetrofitClient.kt` (`URL_GATEWAY`).
3. Sincronizar el proyecto con Gradle (**Sync Project with Gradle Files**).
4. Ejecutar la aplicación en un emulador o dispositivo físico con **Android 7.0 (API 24)** o superior (`compileSdk` / `targetSdk` 37).
