# KONECTA UPDATE CENTER

Canal central oficial de metadatos de versiones de KONECTA ERP.

## Manifiesto estable

- Archivo: [manifest.json](./manifest.json)
- Endpoint HTTPS para consumo desde Apps Script:
  https://raw.githubusercontent.com/KORE97/konecta-updates/main/manifest.json

## Diseño de distribución

- Todas las instalaciones KONECTA consultan este manifiesto central.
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
