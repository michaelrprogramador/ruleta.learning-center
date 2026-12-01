# Duelo de Respuestas — Learning Center (versión 3)

**URL pública:** https://michaelrprogramador.github.io/ruleta.learning-center/juego-equipos/

La aplicación es un sitio estático: funciona en GitHub Pages sin instalar paquetes y no requiere inicio de sesión para jugar. **No modificar** \`/index.html\` de la ruleta.

## Cómo usar el juego

1. Abre el enlace y despliega **Panel del docente**.
2. Personaliza nombres, colores y personajes de ambos equipos.
3. Crea bancos de preguntas con la opción **Nuevo juego**. Cada banco incluye preguntas con cuatro opciones y una única respuesta correcta.
4. Puedes **agregar, editar, duplicar, mover o eliminar** preguntas dentro del banco. Los cambios se guardan automáticamente en el navegador.
5. Define cantidad de preguntas, orden aleatorio, repetición, sonidos y reducción de movimiento. Usa **Aplicar y comenzar nueva partida** para iniciar la ronda con esa configuración.
6. Cierra el panel del docente antes de proyectar. Los equipos eligen una opción A/B/C/D. Pulsa **Revelar respuestas** para evaluar simultáneamente y sumar puntos.
7. Usa **Exportar todos los juegos** para una copia JSON y **Importar preguntas** en otro dispositivo. La importación agrega bancos; no reemplaza los anteriores.

**Limitación:** En una pantalla proyectada, las elecciones de cada equipo son visibles en los botones antes de la revelación, pero la respuesta correcta no se muestra hasta revelar. No existe todavía modo multijugador en dispositivos separados.

## Persistencia local

- Clave actual: \`lc-duelo-bancos-v3\`.
- Migra la versión anterior \`lc-duelo-bancos-v2\` y, si procede, preguntas antiguas de \`lc-duelo-preguntas-v1\`.
- GitHub Pages **no guarda las preguntas creadas por el docente**. Se almacenan en el navegador. Si se borran los datos del navegador pueden perderse: exporta respaldos.

## Sincronización opcional con Firebase

La aplicación incluye un conector manual para Firebase Authentication y Cloud Firestore. No está activo por defecto ni existe una nube configurada automáticamente. Para usarlo:

1. Crea un proyecto propio en https://console.firebase.google.com/.
2. En **Authentication → Sign-in method**, habilita Google como proveedor de inicio de sesión.
3. Agrega \`michaelrprogramador.github.io\` a los dominios autorizados del proveedor en Firebase Authentication. Verifica en la consola los requisitos vigentes.
4. En **Firestore Database**, crea una base de datos y publica las reglas de seguridad de \`firestore.rules\` incluidas en este directorio. **Nunca uses reglas que permitan escritura anónima global.**
5. Registra una aplicación Web dentro de Firebase. Copia su objeto público \`firebaseConfig\`, con \`apiKey\`, \`authDomain\`, \`projectId\` y \`appId\` al panel del docente.
6. Pulsa **Conectar con Google**, autoriza tu cuenta y selecciona **Subir mis juegos**.
7. Desde otro computador abre el mismo enlace, configura Firebase e inicia sesión con la **misma cuenta de Google**. Pulsa **Recuperar desde la nube**.
8. **Subir** y **recuperar** son acciones manuales; no existe sincronización en tiempo real ni resolución automática de conflictos. Antes de reemplazar información local, exporta una copia.

Los parámetros del SDK web son identificadores públicos, **no contraseñas privadas**. Sin embargo, deben acompañarse de reglas de seguridad adecuadas. La aplicación no necesita recoger nombres reales ni datos personales de estudiantes. Los estudiantes no necesitan iniciar sesión.

## Accesibilidad y compatibilidad

- Contraste alto, controles grandes y navegación básica con teclado.
- Botón de pantalla completa (puede depender del navegador).
- Sonido desactivado por defecto; animaciones reducidas disponibles y soporte de \`prefers-reduced-motion\`.
- Gráficos SVG locales incrustados; sin imágenes ni rutas relativas externas que fallen con GitHub Pages.
- Todos los personajes resultan ilesos y regresan al siguiente turno.

## Verificación recomendada

Tras la publicación, ensaya: creación/edición/duplicación de preguntas, cambio de banco, reinicio de marcador, respuestas de ambos equipos, selección de personajes, exportación/importación, recarga del navegador, móvil/proyector y (si se configura) conexión a Firebase. Asegúrate de no perder los datos que ya estaban guardados.
