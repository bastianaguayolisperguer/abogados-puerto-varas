# Mantenimiento solicitado el 10 de diciembre de 2026

Preparación: 13 de diciembre de 2026. Estado: pendiente de QA visual y publicación.

- Orden: Javier, Silvana, María José, William, Valentina.
- María José: Abogada · Socia Fundadora y LinkedIn confirmado.
- Segundo teléfono: +56 9 9153 9861; primer teléfono sin cambios.
- Facilidades de pago: WhatsApp de María José; encabezado, hero, botón flotante y formulario: Javier.
- JSON-LD: tres fundadores, cinco profesionales, teléfonos y perfiles actualizados; FAQ conservada.
- Fotografías originales optimizadas: Silvana 640 × 800 (100162 bytes), William 720 × 900 (92577 bytes). Los SHA Git de los archivos coinciden con los JPG locales. La nueva ruta de William evita caché antigua.
- Verificación estática: orden, cargo, enlaces, teléfonos, formulario, JSON-LD, FAQ, CSS, metadatos, robots y dimensiones declaradas: satisfactorios. No equivale a QA de navegador.
- No se modifican DNS, SSL, Search Console ni configuración publicitaria.

## Publicación

Actualizar lastmod con la fecha efectiva del despliegue (no anticipar una publicación no realizada). Verificar vista previa, imágenes, consola, menú, formulario sin enviar mensajes, responsive y rutas de rastreo antes del merge. Después, verificar dominio público, HTTPS y redirección WWW.

## Rollback

Referencia anterior: `39a6a8dff61b0345aba6ec5d5ae8291ba246d40c`. Si el despliegue resulta defectuoso, revertir el merge mediante un PR o restaurar el despliegue previo de Cloudflare Pages y reconciliar main; no usar force push.

## Revisión complementaria del PR #3

- Commit revisado: `af22183b482b7f662e3dddd29a09e25c02b41d17`.
- Cloudflare Pages: check de despliegue de preview completado con éxito para ese commit.
- Las seis rutas de imagen HTML y las cinco imágenes Person de JSON-LD existen en el árbol de Git. `robots.txt` y `sitemap.xml` también existen.
- El entorno de revisión no pudo acceder por red al preview. No se declara validación de navegador, consola, HTTP o producción.
- Se sincroniza el checklist SEO operativo con los cambios de diciembre y las confirmaciones históricas de octubre. Los informes históricos quedan intactos.
- Se conserva lastmod hasta determinar la fecha real de publicación.
