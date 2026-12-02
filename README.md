# Copia estática de tirpaub.es para Hostinger y GitHub

## Qué contiene esta copia
Copia estática de páginas públicas de `tirpaub.es` con assets locales (CSS, JS, fuentes, imágenes y vídeo), preparada para:

- despliegue en Hostinger (Apache, `public_html`),
- publicación como repositorio en GitHub.

Incluye rutas públicas principales (`/`, `/ascensor-acuatico-piscinas/`, `/servicios/` y subpáginas, `/contacto/`, legales, `/gracias/`, `/guias/` y artículos) y `404.html`.

## Estructura
- `index.html`
- `ascensor-acuatico-piscinas/index.html`
- `servicios/**/index.html`
- `contacto/index.html`
- `guias/**/index.html`
- `assets/`
- `_next/`
- `.htaccess`

## Subir a Hostinger (hPanel)
1. Entrar en **hPanel → Archivos → Administrador de archivos**.
2. Abrir `public_html`.
3. Subir y extraer `tirpaub_hostinger.zip` dentro de `public_html`.
4. Verificar que `public_html/index.html` existe.

## Subir por FTP
1. Conectar por FTP/SFTP.
2. Ir a `public_html`.
3. Subir el contenido de esta copia (no carpeta contenedora).
4. Confirmar `index.html` en la raíz.

## Cómo actualizar
1. Regenerar espejo estático.
2. Reemplazar archivos.
3. Revisar enlaces y recursos.
4. Hacer commit y volver a generar ZIP.

## Publicar en GitHub
```bash
git remote add origin https://github.com/TU_USUARIO/TU_REPO.git
git push -u origin main
```

## Qué no funciona en estático
1. **Formulario con subida de archivos**: en estático no hay backend para adjuntos.
   - Se mantiene el correo `comercial@tirpaub.es` mediante `mailto`.
   - Los archivos deben adjuntarse manualmente desde el cliente de correo.
2. **/admin**: excluido de esta copia.
3. Funciones server-side/API no están disponibles en modo estático.

## Nota sobre chat y contacto
- El widget de chat del frontend se mantiene en la copia.
- Se conservan enlaces directos de teléfono, email y WhatsApp visibles en la web.
