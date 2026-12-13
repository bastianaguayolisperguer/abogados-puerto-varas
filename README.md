# Abogados Puerto Varas

Landing page oficial de **Abogados Puerto Varas**, un estudio jurídico con atención en Puerto Varas, Región de Los Lagos, Chile.

- Sitio: <https://abogadospuertovaras.cl>
- Repositorio: `bastianaguayolisperguer/abogados-puerto-varas`
- Rama productiva: `main`
- Hosting: Cloudflare Pages
- DNS: Cloudflare
- Registrador: NIC Chile

## Stack

Sitio estático sin frameworks ni dependencias de ejecución:

- HTML5 semántico.
- CSS embebido en `index.html`.
- JavaScript nativo para navegación, animaciones y formulario de WhatsApp.
- Recursos JPG locales optimizados para la interfaz, el equipo y los metadatos sociales.
- Archivos estándar de rastreo para buscadores.

No existe un proceso de compilación. Cloudflare Pages publica los archivos estáticos desde la raíz del repositorio.

## Estructura

```text
.
├── assets/
│   ├── brand-abogados-puerto-varas.jpg
│   └── team/
│       ├── javier-mancilla-rojas.jpg
│       ├── maria-jose-merino-santander.jpg
│       ├── silvana-florencia-rosas-urra.jpg
│       ├── valentina-vasquez-fuentes.jpg
│       ├── william-david-diaz-galvez.jpg (histórico)
│       └── william-david-diaz-galvez-202612.jpg
├── docs/
│   ├── checklist-seo.md
│   ├── informe-final-abogados-puerto-varas.md
│   ├── informe-tecnico.md
│   ├── mantenimiento-2026-12-10.md
│   ├── mensaje-entrega-cliente.md
│   └── resumen-ejecutivo-cliente.md
├── index.html
├── robots.txt
├── sitemap.xml
└── README.md
```

## Despliegue GitHub → Cloudflare Pages

1. Los cambios se desarrollan en una rama separada.
2. Se abre un Pull Request hacia `main`.
3. Se revisan contenido, enlaces y validaciones.
4. Al integrar el Pull Request, la conexión existente entre GitHub y Cloudflare Pages inicia el despliegue automático.
5. Cloudflare Pages publica la nueva versión en el dominio configurado.

El dominio raíz y `www` respondieron correctamente por HTTPS durante la revisión del 6 de octubre de 2026. Las mejoras SEO de octubre se integraron en los PR #1 y #2. El mantenimiento de diciembre se publica cuando su PR se integra en `main` y finaliza el despliegue de Cloudflare Pages.

## Cómo actualizar el sitio

1. Crear una rama desde la versión actualizada de `main`.
2. Editar `index.html` y los recursos estrictamente necesarios.
3. Para nuevas fotografías del equipo, usar nombres descriptivos, optimizarlas para web y guardarlas en `assets/team/`.
4. Si se agregan páginas públicas, incorporarlas a `sitemap.xml` y revisar enlaces internos.
5. Mantener el canonical de cada página apuntando a su URL preferida.
6. Validar HTML, JSON-LD, enlaces, accesibilidad básica y visualización responsive.
7. Hacer commits claros y abrir un Pull Request.
8. Revisar el despliegue de vista previa antes de integrar.

## Mantenimiento de diciembre de 2026

La actualización solicitada el 10 de diciembre incorpora las fotografías confirmadas de Silvana y William, el orden y cargo de María José, su LinkedIn y el teléfono secundario. El botón de facilidades de pago apunta a María José; los tres botones generales y el formulario conservan a Javier. La fotografía anterior de William se conserva como recurso histórico sin referencia en el HTML vigente. Ver `docs/mantenimiento-2026-12-10.md` para validaciones y rollback.

## Checklist de publicación

- [ ] Revisar textos, teléfonos, dirección y enlaces de WhatsApp.
- [ ] Confirmar que los enlaces externos usen `target="_blank"` con `rel="noopener noreferrer"`.
- [ ] Confirmar que las fotografías tengan `alt` descriptivo y que no exista una imagen atribuida sin fuente confirmada.
- [ ] Validar que `index.html`, `robots.txt` y `sitemap.xml` respondan con estado HTTP 200.
- [ ] Comprobar canonical, meta robots, Open Graph y Twitter Card.
- [ ] Validar los datos estructurados con una herramienta compatible con Schema.org.
- [ ] Probar el formulario en escritorio y dispositivo móvil.
- [ ] Revisar la vista previa de Cloudflare Pages.
- [ ] Integrar el Pull Request en `main`.
- [ ] Verificar el dominio final después del despliegue.

## Próximos pasos SEO

- Crear o reclamar el Perfil de Empresa de Google con datos reales del estudio.
- Mantener la propiedad de dominio en Google Search Console y supervisar su estado; la verificación, envío inicial del sitemap y solicitud de indexación fueron confirmados por el administrador en octubre de 2026.
- Obtener reseñas reales de clientes sin incentivos ni contenido fabricado.
- Crear páginas internas por área legal en una segunda fase.
- Publicar contenido jurídico útil y local, revisado profesionalmente.
- Verificar periódicamente la redirección permanente de `www` al dominio raíz, configurada durante la intervención anterior; el canonical declara el dominio raíz como preferido.

La optimización técnica facilita el rastreo y la comprensión del sitio, pero no garantiza posiciones específicas en buscadores.
