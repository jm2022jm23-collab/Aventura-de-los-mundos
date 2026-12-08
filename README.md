# Aventura entre Mundos — PWA

Proyecto preparado para publicar como sitio estático y aplicación web instalable (PWA).

## Publicar en GitHub Pages
1. Sube el contenido de esta carpeta a la raíz de un repositorio de GitHub.
2. En GitHub abre **Settings → Pages**.
3. En **Build and deployment**, elige **Deploy from a branch**.
4. Selecciona la rama `main` y la carpeta `/ (root)`, y guarda.
5. Espera a que GitHub Pages publique la web y abre la URL HTTPS.

## Instalación
- Android/Chrome: usa el botón **Instalar app** cuando el navegador lo ofrezca, o el menú del navegador.
- iPhone/iPad: abre la web en Safari → Compartir → Añadir a pantalla de inicio.
- Escritorio: usa el icono de instalación de la barra de direcciones o el menú del navegador.

El navegador decide cuándo mostrar el aviso automático. En iOS normalmente la instalación se realiza desde el menú Compartir.

## Notas
- El service worker almacena en caché el HTML, el manifiesto y los iconos para permitir la apertura posterior sin conexión.
- La fuente de Google Fonts requiere conexión la primera vez; si no está disponible, se usan fuentes del sistema.
- Para probar el service worker localmente, usa un servidor local (por ejemplo, `python3 -m http.server 8000`) y abre `http://localhost:8000`. No funciona abriendo el HTML mediante `file://`.
