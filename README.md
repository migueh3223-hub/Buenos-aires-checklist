# Buenos Aires Checklist

Aplicación Android para registrar apertura, cierre y novedades de una jornada.

## Funciones
- Selección del trabajador responsable.
- Checklist de apertura y cierre.
- Tareas adicionales los lunes y jueves.
- Estados: completada, pendiente, no realizada y no aplica.
- Registro local de recepción de productos.
- Historial y exportación mensual a Excel.
- Compilación automática del APK mediante GitHub Actions.

## Compilar y descargar
1. En GitHub abre la pestaña **Actions**.
2. Selecciona **Build Android APK** y pulsa **Run workflow** (también se ejecuta al hacer push).
3. Cuando termine correctamente, abre la ejecución y descarga el artefacto **Buenos-Aires-Checklist-APK**.
4. Extrae el ZIP y abre `app-debug.apk` en tu Android.

## Almacenamiento y límites
Los datos se guardan localmente en el almacenamiento del navegador/WebView de este dispositivo. No hay sincronización automática con Google Drive ni copia de seguridad remota. Exporta el Excel periódicamente y conserva una copia. La exportación incluye los registros del mes indicado.
