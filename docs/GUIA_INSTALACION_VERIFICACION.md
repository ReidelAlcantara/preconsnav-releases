# Guía de verificación e instalación detallada

> Documentación operativa del repositorio de releases de PreconsNav. Se actualiza con cada versión publicada.

## 1. Verificación de integridad (SHA-256)

Siempre que descargues un instalador de este repositorio, verifica su integridad antes de instalar:

1. Abre las notas de la release correspondiente y localiza el archivo `checksums.txt`.
2. Compara el hash publicado con el hash del archivo descargado.

**En Windows (PowerShell):**

```powershell
# Calcular el hash del instalador descargado
Get-FileHash .\PreconsNav_0.1.0_x64-setup.exe -Algorithm SHA256

# Comparar contra checksums.txt (Format-Table para lectura cómoda)
Get-Content .\checksums.txt
```

**En Windows (símbolo del sistema):**

```cmd
certutil -hashfile PreconsNav_0.1.0_x64-setup.exe SHA256
```

Si los hashes **no coinciden**: no instales el archivo y repórtalo en [Issues](https://github.com/ReidelAlcantara/preconsnav-releases/issues) indicando la versión, el nombre del archivo y el hash obtenido.

## 2. Instalación paso a paso

### Instalador NSIS (`-setup.exe`, recomendado)

1. Doble clic sobre el `.exe` descargado. Si Windows muestra "Windows protegió tu PC" (SmartScreen, común en apps sin firma de código comprada), pulsa **Más información → Ejecutar de todas formas**.
2. Selecciona el idioma del asistente y acepta la licencia MIT.
3. Elige la carpeta de instalación (por defecto `%LOCALAPPDATA%\Programs\PreconsNav`, no requiere permisos de administrador) o instala para todos los usuarios (requiere administrador).
4. Pulsa **Instalar** y, al terminar, **Ejecutar PreconsNav**.
5. La primera apertura carga la base PRECONS III incluida en el instalador (unos segundos con animación de carga); después la app queda disponible offline.

### Instalador MSI (entornos corporativos)

```powershell
# Instalación silenciosa por política/GPO:
msiexec /i PreconsNav_0.1.0_x64_en-US.msi /qn
```

## 3. Desinstalación

- **NSIS:** Configuración de Windows → Aplicaciones → PreconsNav → Desinstalar (o el `uninstall.exe` de la carpeta de instalación).
- **MSI:** `msiexec /x PreconsNav_0.1.0_x64_en-US.msi /qn`.

La desinstalación puede conservar la base de datos local si marcas "conservar datos" al preguntar; úsala para actualizar sin perder favoritos e historial.

## 4. Actualizaciones

- **Automáticas:** la app comprueba en cada apertura (si hay red) si existe versión nueva y ofrece actualizar en un clic; el descargador reintoma descargas interrumpidas, pensado para conexiones intermitentes.
- **Manual:** descarga el nuevo instalador desde [Releases](https://github.com/ReidelAlcantara/preconsnav-releases/releases) e instálalo sobre la versión anterior (no hace falta desinstalar).

## 5. Preguntas frecuentes

**¿Necesito internet para usar la app?** No. Toda la consulta de la jerarquía y de los renglones funciona offline; internet solo se usa para actualizar la base de datos o la propia app.

**¿Dónde está la base de datos en mi PC?** En `%APPDATA%\PreconsNav\` (SQLite). Puedes copiarla a otro equipo para llevar la base actualizada sin gastar datos.

**La app no arranca / pantalla en blanco.** Verifica que WebView2 Runtime esté instalado (Microsoft Edge lo trae integrado en Windows 10/11 actualizados). Descarga: <https://developer.microsoft.com/microsoft-edge/webview2/>

**¿Cuánto consume una actualización de la base?** Solo el delta comprimido de la versión (típicamente decenas de KB), nunca la base completa.

---

*Última actualización: 2026-12-02 — Sección 1 (preparación del repositorio; primera release llegará con la Fase 3).*
