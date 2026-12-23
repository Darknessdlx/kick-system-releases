# Kick System — Descargas y Actualizaciones Oficiales (Windows)

Este repositorio se utiliza **exclusivamente** para distribuir instaladores oficiales firmados y metadatos de actualización automática (`latest.json`) de **Kick System** para Windows 10/11 (64 bits).

> El código fuente del producto es privado y **no** se publica en este repositorio.

---

## Descarga rápida (última versión)

- **[Ir a la última versión publicada (Releases / Latest)](https://github.com/Darknessdlx/kick-system-releases/releases/latest)**
- **Instalador recomendado (NSIS `.exe`):** `Kick.System_1.0.0_x64-setup.exe` *(instalación rápida por usuario, compatible con actualizaciones integradas)*
- **Instalador alternativo (WiX `.msi`):** `Kick.System_1.0.0_x64_es-ES.msi` *(entornos corporativos / IT)*

---

## Requisitos e instalación

- **Sistema operativo:** Windows 10 o Windows 11 (64 bits).
- **Operación:** **100% offline** (incluye prueba gratuita automática de 14 días).
- **Actualizaciones:** Tus torneos, resultados, presets y licencia se conservan al instalar una versión nueva encima.

### Nota sobre Windows SmartScreen

Mientras las primeras versiones (`v1.0.x`) se distribuyen sin certificado comercial de firma de código, Windows SmartScreen puede mostrar la pantalla *"Windows protegió su PC"*:

1. Verifica opcionalmente la integridad del instalador con `SHA-256` (ver abajo).
2. Haz clic en **Más información**.
3. Haz clic en **Ejecutar de todas formas**.

---

## Verificación de integridad (`SHA-256`)

Descarga `SHA256SUMS.txt` desde el mismo release y ejecuta en PowerShell dentro de la carpeta de descarga:

```powershell
Get-FileHash .\Kick.System_1.0.0_x64-setup.exe -Algorithm SHA256
```

Compara el resultado con el hash listado en `SHA256SUMS.txt`.

---

## Metadatos del actualizador automático

El endpoint público utilizado de forma opcional por Kick System para comprobar nuevas versiones es:

```text
https://github.com/Darknessdlx/kick-system-releases/releases/latest/download/latest.json
```

Los instaladores están firmados criptográficamente (`.exe.sig`) con la clave oficial de publicación de Kick System.