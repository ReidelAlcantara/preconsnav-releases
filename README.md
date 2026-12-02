# PreconsNav — Releases de Escritorio 📦

> **Instaladores oficiales de PreconsNav**, el navegador moderno del PRECONS III (Sistema de Precios de Construcción y Montaje de Cuba, Resolución 173/2025 — MICONS) para presupuestistas de la construcción.

Este repositorio **público** almacena y distribuye los instaladores de la aplicación de **escritorio para Windows** (construida con Tauri 2), junto con sus checksums de verificación y su documentación de instalación. El código fuente y el desarrollo viven en el repositorio privado principal.

## 📥 Descargar la última versión

1. Ve a la pestaña [**Releases**](https://github.com/ReidelAlcantara/preconsnav-releases/releases).
2. Descarga el instalador de la versión más reciente:
   - **`PreconsNav_<versión>_x64-setup.exe`** — instalador NSIS (recomendado para la mayoría de los usuarios).
   - **`PreconsNav_<versión>_x64_en-US.msi`** — instalador MSI (para entornos corporativos que lo requieran).
3. (Opcional pero recomendado) Verifica la integridad del archivo descargado comparando su hash SHA-256 con el publicado en las notas de la release (`checksums.txt`).

```powershell
# Verificación en PowerShell (Windows):
Get-FileHash .\PreconsNav_0.1.0_x64-setup.exe -Algorithm SHA256
```

## 🔐 Verificación de integridad

Cada release incluye un archivo `checksums.txt` con los hashes SHA-256 de todos los artefactos publicados. Compara el hash de tu archivo descargado con el correspondiente antes de instalar; si no coinciden, no instales y repórtalo en la pestaña [Issues](https://github.com/ReidelAlcantara/preconsnav-releases/issues).

## 🖥️ Requisitos del sistema

| Requisito | Detalle |
|---|---|
| Sistema operativo | Windows 10 (64 bits) o superior |
| WebView2 | Incluido en Windows 10/11 recientes; el instalador lo descarga automáticamente si falta |
| Espacio en disco | ~50 MB (instalación) |
| Memoria | 4 GB de RAM recomendados |
| Conexión | **No requerida**: la app funciona 100 % offline (solo se usa red para actualizar la base de datos) |

## 🚀 Instalación

1. Ejecuta el instalador descargado (`.exe` o `.msi`).
2. Sigue el asistente (siguiente → siguiente → instalar).
3. Al abrir PreconsNav por primera vez, la base de datos PRECONS III incluida se carga localmente: la aplicación queda lista para consultar incluso sin conexión.
4. Cuando haya red disponible, la app comprobará automáticamente si existe una versión más reciente de la base de datos y la descargará por diferencias (consumo mínimo de datos).

## 🔄 Actualizaciones

La aplicación incorpora **auto-actualización** (Tauri Updater): al publicarse una nueva versión en este repositorio, la app lo detecta y ofrece actualizar con un clic, sin reinstalar manualmente.

## 📋 Historial de versiones

El changelog completo del producto vive en el repositorio principal; cada release aquí enlaza sus notas de versión con el detalle de cambios (novedades, correcciones y cambios de la base de datos).

## 🗂️ Estructura de este repositorio

```
preconsnav-releases/
├── README.md            ← este archivo (guía de descarga e instalación)
├── docs/                ← instrucciones detalladas por versión, guía de verificación
└── (artefactos binarios en GitHub Releases, no en el árbol git)
```

> Los binarios se publican como **assets de GitHub Releases** (no se versionan en el árbol del repo), lo que mantiene el repositorio liviano y las descargas rápidas.

## 🐛 Reportar problemas

¿Encontraste un error o tienes una sugerencia? Abre un issue en la pestaña [Issues](https://github.com/ReidelAlcantara/preconsnav-releases/issues) describiendo: versión de la app, sistema operativo, pasos para reproducir el problema y, si aplica, el renglón o código PRECONS involucrado.

## 👥 Autores

- **Reidel Alcantara Castellano** — orquestador del proyecto ([@ReidelAlcantara](https://github.com/ReidelAlcantara))
- **GLM 5.3** (z.ai) — agente de desarrollo

## 📄 Licencia

El código se distribuye bajo licencia MIT (ver el repositorio principal). Las normas PRECONS III son información pública del MICONS; PreconsNav solo las organiza para consulta.

---

*Los instaladores de escritorio aún no han sido publicados: la primera release llegará con la Fase 3 del desarrollo (aplicación de escritorio). Este repositorio queda desde ya preparado y documentado para recibirla.*
