# TBD: The Twitter Archival System

**Español** | [中文文档](./README_zh.md)

Un sistema robusto y auto-alojado para sincronizar, archivar y explorar tus marcadores de Twitter/X localmente.

Originalmente comenzado como un **Twitter Bookmarks Downloader**, **TBD** ha evolucionado hasta convertirse en tu **Twitter Backup Daemon** personal, actuando como el **Twitter Bookmarks Depot** definitivo para tu colección de medios local.

## ¿Por qué TBD?

La mayoría de las herramientas dependen de APIs costosas o de un scraping frágil. **TBD** adopta un enfoque diferente: **Intercepción Pasiva**.

Ejecuta un servidor local y utiliza un userscript de navegador para interceptar los *mismos datos* que tu navegador recibe de Twitter.

- **Sin necesidad de claves de API**: Si puedes verlo, TBD puede guardarlo.
- **Sincronización Real**: No es una exportación puntual; es una biblioteca local persistente y sin duplicados.
- **Prioridad en Medios**: Se enfoca en preservar imágenes y videos de la más alta calidad antes de que sean eliminados o el usuario sea suspendido.
- **Centrado en la Privacidad**: Tus datos permanecen en tu máquina en una base de datos SQLite local.

## Características

- **🔄 Auto-Sincronización**: Auto-scroll de un solo clic para obtener todo tu historial de marcadores.
- **📹 Daemon de Medios**: Un trabajador en segundo plano descarga automáticamente imágenes y videos de la más alta calidad con un **salto inteligente** de archivos ya existentes.
- **🕰️ Fidelidad de Línea de Tiempo**: Establece la fecha de modificación del archivo según la **fecha de publicación original del tweet**, manteniendo tu colección local ordenada cronológicamente.
- **🗄️ Base de Datos SQLite**: Elimina tweets duplicados y almacena metadatos de manera eficiente.

* **🧠 Modos Smart & Force**: Elige entre sincronizaciones incrementales rápidas o una recuperación histórica profunda.
* **🔧 Resiliente**: El parseo de capas múltiples (Struct + Regex Fallback) garantiza que siga funcionando incluso cuando la API de Twitter cambie.

## 🚀 Estado y Hoja de Ruta

- [x] Sincronizar marcadores (Modos Incremental & Force)
- [x] Descarga automática de medios de marcadores (Imágenes y Videos)
- [ ] UI de galería/navegador de marcadores local

## Arquitectura

1.  **Frontend (Userscript)**: Se engancha a `XMLHttpRequest` en `x.com` para capturar datos silenciosamente.
2.  **Backend (Go)**: Un daemon ligero (`:41008`) que parsea los datos, gestiona la base de datos SQLite y maneja las descargas pesadas de medios.

## Primeros Pasos

### 1. Backend

Asegúrate de tener instalado [Go](https://go.dev/dl/).

```bash
git clone https://github.com/rainux/twitter-bookmarks-downloader.git tbd
cd tbd
go build -o tbd .
./tbd
```

### 2. Frontend

1.  Instala **Tampermonkey**.
2.  Crea un nuevo script utilizando el contenido de `sync-bookmarks.user.js`.
3.  Abre tus **[Marcadores de Twitter](https://x.com/i/bookmarks)** y utiliza el panel de control de TBD en la esquina inferior izquierda.

---

## Licencia

Este proyecto está bajo la Licencia MIT; consulta el archivo [LICENSE](LICENSE) para más detalles.

## Descargo de Responsabilidad

Esta herramienta es únicamente para archivo personal. Por favor, respeta los derechos de autor de los creadores de contenido y los TOS de Twitter.
