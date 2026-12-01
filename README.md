# AppSupabase UTEQ — Telemática

## Abrir y ejecutar
1. Extraer este ZIP en una carpeta NUEVA. No sobrescribir el proyecto anterior.
2. Android Studio > File > Open > SUPABASE_KOTLIN_ALUMNOS (contiene settings.gradle.kts).
3. La conexión publicable existente se conserva en supabase.properties (excluido de Git). No contiene contraseña de inicio de sesión. Android Studio regenerará local.properties para tu SDK.
4. JDK 17, Gradle 8.13, compileSdk 36, minSdk 26, targetSdk 33. Sincronizar y ejecutar Pixel 6 API 33. Iniciar sesión con la cuenta autorizada existente.
5. Semestres y materias > Segundo nivel > Cálculo Integral. Debe mostrar 12 alumnos DEMO si se importó el catálogo y las matrículas anteriores. El directorio inicial muestra todos los alumnos clasificados como Telemática, no todos los registros de la base.

## Base de datos
No borrar ni volver a importar tablas. Los 37 alumnos originales y los DEMO de Software quedan intactos. Los alumnos sin carrera/nivel confirmados no aparecerán en los filtros hasta que se clasifiquen correctamente y se matriculen.
Ejecutar sql/07_verificar_filtros.sql únicamente si se desea verificar los datos. sql/06_telematica_demo_opcional.sql es el script anterior para recuperar datos faltantes; no se requiere si ya existen las 53 materias y 636 matrículas DEMO. Mantener la autenticación y RLS, no usar claves secretas. Los datos DEMO son simulados.

## Cambios
- Quitado app/app, que contenía copias de archivos no compilados. settings.gradle.kts incluye solamente :app.
- MainActivity2 activo: materias filtradas por carrera y nivel; alumnos filtrados por materia_id, nivel_materia y carrera en alumnos_por_materia (vista security_invoker).
- Estado persistente y cancelación de consultas anteriores al cambiar selección.
- MainActivity: directorio de Telemática, conserva inicio de sesión.
- Encabezados y pies de página unificados.
- Noticias, vídeos, revistas y Glide conservados.

Validación estática realizada; falta compilación y ejecución en Android Studio y conexión al servidor real.

## Actualización: visor interno y presentación de alumnos
- Abrir este ZIP en carpeta nueva. No copiar dentro de app/ ni app/app/.
- Ejecutar únicamente sql/08_nombres_y_avatares.sql en Supabase SQL Editor. No volver a importar los SQL anteriores. No elimina filas ni cambia identificadores, matrículas, permisos o correos. Quita el sufijo (DEMO) de los nombres sintéticos de Telemática y Software; foto recibe avatar:N si estaba vacía. Las referencias locales se resuelven en esta versión de la app, no son URL públicas. Los alumnos simulados mantienen una indicación discreta de registro simulado y correos reservados example.invalid. Las fotos reales quedan intactas. Incluso antes de ejecutar el SQL, Android puede resolver los avatares de los registros sintéticos por su correo.
- Noticias: LEER MÁS abre PublicacionDetalleActivity con WebView institucional. Videos: VER VIDEO abre el reproductor YouTube embebido mediante su ID y Referer de la app; se necesita conexión, WebView actualizado y permiso de reproducción del propietario del video. Revistas: LEER REVISTA abre PDF mediante PdfRenderer (anterior/siguiente), o Issuu dentro del WebView si esa es la URL registrada. El botón Abrir original usa Intent ACTION_VIEW, conforme a la consigna; es opcional. No se transmiten claves Supabase a las páginas.
- El lector PDF descarga únicamente desde el dominio institucional mediante HTTPS, limita a 100 MB y conserva temporalmente la revista en caché privada. Los documentos no compatibles o sitios que bloqueen WebView tienen opción de enlace original. Los avatares son ilustraciones originales reutilizadas, no fotografías de personas reales.
- No subir supabase.properties ni datos personales de alumnos a GitHub. No ejecutar los scripts antiguos de generación de alumnos después del SQL 08 si no se desea restaurar los sufijos.
