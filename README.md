# KONECTA UPDATE CENTER

Canal central oficial de metadatos de versiones de KONECTA ERP.

## Manifiesto estable

- Archivo: [manifest.json](./manifest.json)
- Endpoint HTTPS que consultan las instalaciones:
  https://raw.githubusercontent.com/KORE97/konecta-updates/main/manifest.json

El endpoint RAW está disponible sin depender de GitHub Pages.

## Integridad de paquetes

Las publicaciones que incluyan un ZIP deben registrar:

- `packageUrl`: URL HTTPS donde se obtiene el paquete.
- `packageSha256`: SHA-256 hexadecimal de 64 caracteres, calculado sobre los bytes finales del ZIP.
- `packageSizeBytes`: tamaño del ZIP en bytes.

El administrador debe verificar la huella antes del despliegue. SHA-256 detecta cambios del archivo, pero no reemplaza una firma digital ni prueba por sí solo el origen del paquete.

## GitHub Pages

Este repositorio incluye una página informativa y un workflow de despliegue en `.github/workflows/pages.yml`.

Para publicar la página:
1. Abre **Settings → Pages**.
2. En **Build and deployment → Source**, selecciona **GitHub Actions**.
3. Comprueba el workflow **Deploy KONECTA Update Center to GitHub Pages** en Actions.

La página informativa, cuando Pages esté activado, estará en:
https://kore97.github.io/konecta-updates/

## Política de distribución y privacidad

- Todas las instalaciones KONECTA consultan el mismo manifiesto central.
- Cada instalación conserva sus propias hojas, archivos, usuarios y respaldos.
- El repositorio es público y contiene solamente metadatos y documentación.
- No subir a este repositorio el código fuente de KONECTA, hojas de clientes, respaldos, OAuth tokens, claves, contraseñas, archivos `.clasp.json` ni credenciales.
- Los paquetes de código se generan de forma privada en Drive. No activar "cualquiera con el enlace" automáticamente.
- Antes de usar un paquete con clientes, definir un alojamiento de distribución protegido, probar en staging y revisar la lista de archivos.

## Publicar una versión

1. Preparar y probar la versión en staging.
2. Generar el ZIP privado y calcular su SHA-256 desde KONECTA.
3. Revisar el paquete y publicarlo en un alojamiento HTTPS con acceso apropiado para los clientes autorizados.
4. Actualizar `manifest.json` con versión, notas, URL del paquete, SHA-256, tamaño y requisito de migración.
5. Verificar el ZIP desde una instalación de prueba.
6. Desplegar Apps Script y ejecutar migraciones de forma asistida, siempre con respaldo.

## Versionado

Usar SemVer: `MAYOR.MENOR.PARCHE` (por ejemplo, `1.1.0`).
