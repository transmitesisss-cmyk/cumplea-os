CUMPLEAPP + FIREBASE

1. Crea un proyecto en Firebase Console.
2. En Authentication > Sign-in method, activa Anonymous (esta versión lo utiliza para autenticar el navegador).
3. En Firestore Database, crea la base y publica firestore.rules.
4. En Storage, habilita Firebase Storage y publica storage.rules.
5. La configuración de la aplicación web del proyecto cumpleanos-ffcd4 ya está cargada en firebase-config.js.
6. Sube TODOS los archivos de esta carpeta al mismo directorio del hosting (GitHub Pages, Netlify o Vercel).
7. Abre la web por HTTPS y prueba crear, editar, eliminar y cargar una foto.

CAMBIOS
- Datos de cumpleaños ahora se leen/escriben en Firestore; ya no dependen de Google Sheets ni Apps Script.
- Fotos nuevas se suben a Firebase Storage.
- Se eliminó la integración antigua de Firebase Cloud Messaging que dependía de Apps Script. Las alertas dentro de la app se conservan; notificaciones push con la app cerrada requieren configurar FCM por separado.
- Paleta aplicada: #0e7490, #ECFEFF y #FB7185.

IMPORTANTE SOBRE SEGURIDAD
Las reglas incluidas permiten escritura a cualquier usuario que complete autenticación anónima. Esto sirve como base de prueba, NO como control de acceso privado. Antes de usar datos reales, implementa Firebase Authentication con cuentas autorizadas y reglas por UID/rol. No publiques datos personales hasta cerrar ese acceso.

La configuración web de Firebase fue incorporada con los datos proporcionados. Aún debes habilitar Authentication > Anonymous, crear Firestore y Storage y publicar las reglas para que la aplicación pueda conectarse. La conexión real debe probarse desde el hosting.
