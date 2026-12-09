# KONECTA UPDATE CENTER

Canal central oficial de metadatos de versiones de KONECTA ERP.

## Manifiesto estable

- Archivo: [manifest.json](./manifest.json)
- Endpoint HTTPS que consultan las instalaciones:
  https://raw.githubusercontent.com/KORE97/konecta-updates/main/manifest.json

El endpoint RAW ya está disponible y no requiere activar GitHub Pages.

## GitHub Pages

Este repositorio incluye una página informativa y un workflow de despliegue en `.github/workflows/pages.yml`.

Para publicar la página:
1. Abre **Settings → Pages** en este repositorio.
2. En **Build and deployment → Source**, selecciona **GitHub Actions**.
3. Abre **Actions** y confirma que el workflow `Deploy KONECTA Update Center to GitHub Pages` finalice correctamente.

Una vez publicado, la página informativa estará en:
https://kore97.github.io/konecta-updates/

## Política de distribución

- Todas las instalaciones KONECTA consultan este mismo manifiesto central.
- Cada instalación conserva sus propias hojas, archivos, usuarios y respaldos.
- Publicar una versión en este repositorio **no despliega** código de Google Apps Script.
- La instalación y las migraciones son asistidas y requieren autorización del administrador.
- Los paquetes publicados deben contener solamente código y archivos de distribución. Nunca subir datos de clientes, respaldos, credenciales, tokens OAuth ni secretos.

## Publicar una versión

1. Preparar y probar la versión en un proyecto de staging.
2. Crear y verificar el paquete de distribución.
3. Publicar el paquete en GitHub Releases o en otro alojamiento HTTPS.
4. Actualizar `manifest.json` con versión, notas, URL del paquete, URL de despliegue y requisitos de migración.
5. Verificar el manifiesto y el paquete desde una instalación de prueba.
6. Comunicar la actualización a los administradores para que ejecuten el despliegue asistido.

## Versionado

Usar SemVer: `MAYOR.MENOR.PARCHE` (por ejemplo, `1.1.0`).
