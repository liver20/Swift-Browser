<p align="center">
  <img src="swiftbrowser-icon.png" alt="Swift Browser Logo" width="128" height="128" />
</p>

<h1 align="center">Swift Browser</h1>

<p align="center">
  <strong>Navegador web moderno para Android construido en Kotlin y Jetpack Compose</strong><br />
  Fluidez real a 120 Hz · Material 3 & Glass · Bloqueador estilo uBlock · VPN WireGuard · NextDNS · Sincronización en Google Drive
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Android-10%2B%20(API%2029)-3DDC84?logo=android&logoColor=white" alt="Android 10+" />
  <img src="https://img.shields.io/badge/Kotlin-2.x-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white" alt="Jetpack Compose" />
  <img src="https://img.shields.io/github/v/release/liver20/Swift-Browser?label=Release&color=173873" alt="Latest Release" />
</p>

---

## Acerca del proyecto

**Swift Browser** es un navegador ligero, rápido y centrado en la privacidad para Android. Nace con el objetivo de ofrecer una experiencia fluida a **120 Hz** sin telemetría ni funciones superfluas, integrando en una única app herramientas clave como bloqueo de anuncios y rastreadores, túnel VPN WireGuard, NextDNS, modo oscuro inteligente y sincronización privada mediante tu propia cuenta de Google Drive.

---

## Características principales

### Rendimiento y fluidez (120 Hz)
- **Desplazamiento y animaciones fluidas:** optimizado para pantallas de alta tasa de refresco, minimizando recomposiciones y recálculos de estilo en aplicaciones web complejas (SPAs).
- **Gestión inteligente de pestañas (LRU):** pausa automática de pestañas en segundo plano para conservar RAM y batería, con recarga bajo demanda y recuperación automática si el sistema cierra el proceso de renderizado (`onRenderProcessGone`).
- **Back-Forward Cache (BFCache):** navegación hacia atrás instantánea manteniendo la posición exacta del scroll sin recargar la página.
- **Omnibox instantáneo:** sugerencias locales (marcadores e historial) y remotas desde el primer carácter.

### Interfaz Material 3 y estilo Glass
- **Diseño adaptable:** soporte para colores dinámicos del sistema (Material You) y paletas personalizadas con acabado translúcido *Glass*.
- **Barra de direcciones configurable:** elige posición superior o inferior, con línea separadora limpia y auto-ocultación al hacer scroll.
- **Modo Oscuro y AMOLED:** modo oscuro web inteligente con lista blanca por dominio y soporte para fondo negro puro (`#000000`) en pantallas AMOLED.
- **Gestor visual de pestañas:** miniaturas reales capturadas por GPU, organización por grupos de pestañas y accesos rápidos fijables en la página de inicio.

### Privacidad y bloqueo de anuncios
- **Motor de filtrado estilo uBlock Origin:** bloqueo de anuncios y rastreadores a nivel de red y cosmético, con modos configurables y lista blanca por sitio.
- **Navegación sin rastreo:** limpieza automática de parámetros de seguimiento en URLs (`utm_*`, `fbclid`, `gclid`, etc.), bloqueo de banners de cookies y protección contra *fingerprinting*.
- **Control de WebRTC y permisos:** protección de IP o bloqueo total de WebRTC, más control granular de notificaciones web, cámara, micrófono y ubicación.
- **Modo incógnito y seguridad:** sesiones privadas sin rastro, protección opcional contra capturas de pantalla y bloqueo de la app mediante biometría.

### Red integrada
- **VPN WireGuard nativa:** importa tus archivos de configuración `.conf` y activa o desactiva el túnel directamente desde el navegador en un toque.
- **NextDNS integrado:** conecta tu perfil de NextDNS mediante proxy local sin necesidad de instalar aplicaciones adicionales.
- **Modo solo HTTPS y Navegación Segura:** actualización automática a HTTPS y protección integrada de Chromium.

### Productividad y herramientas
- **Sincronización con Google Drive:** guarda y sincroniza marcadores, historial y pestañas abiertas en tu propio Google Drive (sin servidores intermedios).
- **Extensión para escritorio (`chrome-sync-extension/`):** extensión Manifest V3 incluida para sincronizar pestañas y marcadores con Chrome, Brave, Edge u otros navegadores basados en Chromium.
- **Autocompletar nativo (Autofill):** compatibilidad directa con Bitwarden, Proton Pass, KeePassDX, 1Password, Google Password Manager y otros gestores.
- **Utilidades integradas:** visor de PDF nativo, modo lectura limpio, traductor de páginas con retorno a la URL original, gestor de descargas propio, acortador de URLs al compartir y apertura inteligente de enlaces en apps externas (YouTube, Maps, etc.).
- **Actualizaciones OTA:** comprobación y descarga de nuevas versiones directamente desde GitHub Releases.

---

## Instalación

1. Descarga el último `.apk` desde la sección [**Releases**](https://github.com/liver20/Swift-Browser/releases).
2. Abre el archivo en tu dispositivo Android (requiere **Android 10 / API 29** o superior) y permite la instalación de aplicaciones desconocidas si el sistema lo solicita.

---

## Extensión de sincronización para escritorio

El repositorio incluye una extensión para navegadores Chromium en la carpeta `chrome-sync-extension/`:

1. Abre `chrome://extensions` (o el gestor de extensiones de tu navegador).
2. Activa el **Modo de desarrollador**.
3. Pulsa **Cargar descomprimida** y selecciona la carpeta `chrome-sync-extension/`.
4. Inicia sesión con la misma cuenta de Google utilizada en Swift Browser.

---

## Compilación desde código fuente

### Requisitos
- **JDK 17** o superior
- **Android SDK** (`compileSdk = 36`, `minSdk = 29`, `targetSdk = 36`)
- **Gradle Wrapper** incluido en el repositorio

### Pasos

```bash
git clone [https://github.com/liver20/Swift-Browser.git](https://github.com/liver20/Swift-Browser.git)
cd Swift-Browser
./gradlew clean assembleRelease
