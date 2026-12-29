# Kick System — Descargas y Actualizaciones Oficiales

Este repositorio se utiliza **exclusivamente** para distribuir instaladores oficiales firmados, la app Android complementaria y metadatos de actualización automática (`latest.json`) de **Kick System**.

> El código fuente del producto es privado y **no** se publica en este repositorio.

---

## Descargas rápidas

- **Windows (última versión — `v1.5.0`):** [Ir a Releases / Latest](https://github.com/Darknessdlx/kick-system-releases/releases/latest)
  - Recomendado (`.exe` NSIS): `Kick.System_1.5.0_x64-setup.exe` *(compatible con actualizaciones integradas)*
  - Alternativo (`.msi` WiX): `Kick.System_1.5.0_x64_es-ES.msi` *(entornos administrados / IT)*
- **Android (`mobile-v1.0.0`):** [Kick System Control v1.0.0 (.apk)](https://github.com/Darknessdlx/kick-system-releases/releases/tag/mobile-v1.0.0) *(control de juez con vibración real; iPhone funciona directo desde la cámara sin instalar nada)*

---

## Requisitos, licencia y soporte

- **Sistema operativo:** Windows 10 o Windows 11 (64 bits).
- **Operación:** **100% offline** tras activar tu licencia (`.kslic` o serial).
- **Solicitar licencia o soporte:** instala el programa, copia tu **ID de equipo** (`KS-XXXX-XXXX-XXXX`) y envíalo por:
  - **WhatsApp:** `222 208 3318`
  - **Correo:** `wolftkdav@gmail.com`
- **Actualizaciones:** tus torneos, resultados, presets y licencia se conservan al instalar una versión nueva encima.

### Nota sobre Windows SmartScreen

Mientras Kick System se distribuye sin certificado comercial de firma de código, Windows SmartScreen puede mostrar *"Windows protegió su PC"*:

1. Verifica opcionalmente la integridad del instalador con `SHA-256` (ver abajo).
2. Haz clic en **Más información**.
3. Haz clic en **Ejecutar de todas formas**.

---

## Verificación de integridad (`SHA-256`)

Descarga `SHA256SUMS.txt` desde el mismo release y ejecuta en PowerShell dentro de la carpeta de descarga:

```powershell
Get-FileHash .\Kick.System_1.5.0_x64-setup.exe -Algorithm SHA256
```

Compara el resultado con el hash listado en `SHA256SUMS.txt`.

---

## Metadatos del actualizador automático

```text
https://github.com/Darknessdlx/kick-system-releases/releases/latest/download/latest.json
```
