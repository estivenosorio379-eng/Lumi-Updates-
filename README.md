# Lumi Updates

Repositorio oficial de actualizaciones de Lumi. Aquí se publicarán las versiones instalables, la información de cambios y los archivos necesarios para que la aplicación compruebe y descargue nuevas actualizaciones automáticamente.

## Actualizaciones para Android

La aplicación consulta el archivo `latest.json` en la rama `main`. Cuando haya una versión publicada, el manifiesto tendrá esta estructura:

```json
{
  "versionName": "VERSIÓN",
  "versionCode": 0,
  "packageName": "com.lumi.asistente.test",
  "apkUrl": "URL_HTTPS_DEL_APK",
  "sha256": "SHA256_REAL_DEL_APK",
  "releaseNotes": "Resumen de cambios."
}
```

Los valores de versión, enlace y SHA-256 deben corresponder exactamente al APK publicado. No se debe publicar un manifiesto de actualización hasta que el archivo haya sido compilado y verificado.

## Instalación

Lumi comprueba si existe una versión superior, descarga el APK cuando el usuario acepta y verifica su integridad, paquete y firma antes de abrir el instalador de Android. Android siempre solicita la confirmación de instalación.

## Estado

El repositorio está preparado para alojar el manifiesto y los archivos de distribución. Las versiones se anunciarán aquí cuando estén disponibles.
