# Práctica 8 · El Milagrito GDL

Proyecto académico individual de Francisco Mares Guzmán (220580844), CUCEI, Universidad de Guadalajara. Materia: Desarrollo de Aplicaciones Web en la Nube y Móviles. Profesor: ZEUS EMANUEL GUTIERREZ COBIAN. Calendario 2026 B, noviembre de 2026.

## Origen y alcance
El prototipo inicial se creó con Enter/Converge mediante un prompt elaborado con apoyo de ChatGPT. Ante la falta de exportación disponible, esta versión se reconstruyó de forma independiente con HTML, CSS y JavaScript a partir de las capturas y fotografías del proyecto. No es una exportación del código de Enter ni utiliza React. El profesor permitió herramientas alternativas a Replit.

Conserva la estética de tonos crema y verde olivo, galería, servicios, ubicación, formulario local y pie académico. No es el sitio oficial del negocio. No hay pedidos, pagos ni envíos reales de mensajes.

## Ejecutar
No necesita dependencias ni compilación. Desde la carpeta del proyecto, con Python instalado:

    python -m http.server 8000

Abre http://localhost:8000. También puede utilizarse Live Server en Visual Studio Code. Usa un servidor local para probar almacenamiento en vez de abrir el archivo mediante file://.

## Formulario
Valida nombre, correo, motivo y mensaje. Crea un folio y registra fecha; guarda solicitudes en localStorage del mismo navegador. Permite eliminar una solicitud o todas con confirmación. Renderiza entradas mediante textContent para evitar interpretar HTML. No transmite datos al establecimiento. El almacenamiento no está cifrado: usa datos de prueba. Si el navegador bloquea almacenamiento o se llena, muestra un error.

## Archivos
- index.html: contenido y estructura semántica.
- styles.css: diseño adaptable a laptop y móvil.
- app.js: validación y persistencia local.
- assets/: fotografías, imagen editada con IA y logo CUCEI.

## Subir a GitHub
Crea un repositorio público llamado practica8-el-milagrito-gdl. Sube el CONTENIDO de esta carpeta: index.html debe quedar en la raíz del repositorio, junto con styles.css, app.js, README.md y la carpeta assets. No subas solamente el ZIP. Realiza un commit con un mensaje descriptivo.

## Desplegar en Vercel
Importa el repositorio desde tu cuenta de GitHub. Es un sitio estático sin compilación: selecciona Other si requiere elegir un framework, raíz del proyecto la carpeta que contiene index.html, sin comando de build y directorio de salida raíz (.). Comprueba las opciones que muestre el panel antes de desplegar. No necesita variables de entorno.

## Comprobaciones para la entrega
Abre el sitio desplegado en incógnito. Revisa laptop y móvil, enlaces a Maps y teléfono, imágenes y logo. Envía formulario vacío, luego con datos de prueba; recarga para comprobar persistencia y prueba eliminación. Guarda capturas de cada resultado. Agrega aquí los enlaces reales cuando existan:

- Repositorio GitHub: pendiente de crear.
- Sitio Vercel: pendiente de desplegar.

## Fuentes visuales
Fotos del negocio facilitadas por el estudiante a partir de Google Maps. La imagen cafe-editado.png fue editada con IA y reemplaza la fotografía de la taza vista desde arriba. Logo CUCEI recuperado del repositorio previo del estudiante (practica7-react-peliculas/public/escudo-cucei.png). Uso académico; no se atribuye propiedad sobre marcas o fotografías de terceros.

Documentación oficial de configuración de Vercel: https://vercel.com/docs/builds/configure-a-build
