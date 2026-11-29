# Novela Historias

1. Subí todo el contenido de este zip a un repositorio de GitHub (de preferencia PRIVADO, porque incluye la clave de firma de la app).
2. En Actions corré "Build APK" (o hacé un push) y descargá el artefacto "novela-apk".
3. Las actualizaciones siguientes se instalan SOBRE la anterior sin desinstalar: la app se firma siempre con la misma clave (signing/debug.keystore.b64) y el número de versión sube solo en cada build.

Importante: esta versión usa un nombre de paquete nuevo (com.novela.historias). Se instala al lado de la versión vieja, así que no hace falta borrarla. Los datos de la versión vieja no pasan solos: copiá lo que necesites antes de borrarla.
No cambies "appId" en capacitor.config.json ni borres la carpeta signing, o volverás a tener conflictos al actualizar.
