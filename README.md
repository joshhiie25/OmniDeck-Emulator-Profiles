# OmniDeck Emulator Profiles

Configuraciones de referencia para emuladores Android organizadas por gama de dispositivo. Descarga [profiles.json](profiles.json) para consultar permisos, carpetas, modalidad de pantalla, ajustes sugeridos y pruebas realizadas.

Los niveles `low`, `medium` y `high` son puntos de partida. Ajusta el perfil con un juego real y documenta el modelo, la versión de Android y la edición del emulador al aportar resultados. Si dos ediciones comparten un identificador de paquete, documenta la procedencia y la versión con el resultado de la prueba.

El archivo contiene datos y recomendaciones. OmniDeck solo debe aplicar cambios mediante sus integraciones locales, con los permisos que apruebe el usuario. Al contribuir, usa nombres de carpetas genéricos y omite rutas privadas, ROMs, BIOS, claves y datos personales.

## Formato

- `schemaVersion` identifica la estructura del catálogo.
- `emulators` se indexa por identificador de paquete Android.
- `permissions` y `folders` describen los requisitos.
- `display` admite `single`, `dual` y `variant-dependent`.
- `profiles` contiene recomendaciones para las tres gamas.
- `integratedDefaults` contiene escala y filtrado iniciales para los núcleos de OmniDeck. Los ajustes guardados por el usuario tienen prioridad.
- `launchSettings` contiene parámetros de inicio admitidos por integraciones de OmniDeck. PPSSPP 2.0.1 o posterior puede usar `resolutionScale` para una sesión si se activa el perfil desde su ficha.
- `validation` describe el alcance de la prueba realizada.
