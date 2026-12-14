# Piedra Viva · Sitio WordPress

* Sitio en producción: https://piedraviva.gt.tc/
- **Prototipo en Stitch:** https://stitch.google.com/projects/9760726042297367018
- **Repo del Parcial 02:** https://github.com/alejandradelgadoa21-rgb/mi-emprendimiento
- **Autor/a:** Alejandra Delgado · Sección 1

## Contexto de la web

**Piedra Viva** es un emprendimiento dedicado a la instalación y pulido de baldosas, especializado en baldosas microvibradas y líneas reconocidas como Budnik, con terminaciones de alta durabilidad. El sitio está pensado para personas que buscan instalar o restaurar sus pisos y necesitan información clara sobre el servicio, ejemplos y consejos de cuidado antes de cotizar. Cuando alguien llega a la web, el objetivo es que conozca la propuesta técnica del servicio, resuelva dudas prácticas en el blog y solicite una cotización a través de la página de **Contacto**.

## Mi tema

- [ ] **Tema propio:** *(no utilizado)*
- [x] **Tema descargado:** `Twenty Twenty-Five` · https://wordpress.org/themes/twentytwentyfive/

---

## Instrucciones si uso un tema descargado

### Requisitos del tema

| Dato | Mi tema |
|---|---|
| Nombre y enlace a la ficha | [Twenty Twenty-Five](https://wordpress.org/themes/twentytwentyfive/) |
| Gratis o de pago | Gratis (incluido por defecto en WordPress) |
| Tipo (clásico o de bloques) | De bloques (Editor de sitios) |
| Versión de WordPress que requiere | WordPress 6.7 o superior |
| Versión de PHP que requiere | PHP 7.2 o superior |
| Plugins que necesita (si alguno) | Ninguno obligatorio para funcionar |
| Licencia | GNU General Public License (GPL) |

### Cómo llevar mi sitio de Local a producción

## Proceso de creación y publicación del sitio

El sitio web Piedra Viva fue creado directamente en WordPress, utilizando el servicio de alojamiento InfinityFree.

**Dirección de producción:** https://piedraviva.gt.tc/

**Proceso realizado:**

1. Se creó el alojamiento web en InfinityFree.
2. Se instaló WordPress directamente en el servidor.
3. Se seleccionó el tema Twenty Twenty-Five.
4. Se crearon las páginas Inicio, Nosotros, Blog y Contacto.
5. Se incorporaron los contenidos, imágenes y elementos visuales del emprendimiento.
6. Se configuraron los enlaces de navegación y los botones del sitio.
7. Se publicó el sitio para que pudiera ser visitado desde internet.

**Proceso de migración:** No se realizó una migración desde Local WP, porque el sitio se construyó directamente en el servidor de producción.

**Próximas acciones:** Realizar una copia de seguridad, verificar el funcionamiento del sitio, revisar su visualización en dispositivos móviles y ejecutar pruebas de rendimiento con Lighthouse.

- **Plugin de migración que uso:** (por confirmar: nombre y enlace a su ficha). Gratis o de pago: (...). Límites que tiene: (...).
- **Qué se exporta:** entradas, páginas, imágenes, menús y configuración.

Pasos:

1. **En Local:** (por confirmar según método usado).
2. **En producción:** instalar WordPress limpio, instalar el mismo plugin y activar el tema **Twenty Twenty-Five**.
3. **Importa:** (por confirmar según el plugin elegido).
4. **Revisa:** enlaces permanentes, menú, página de inicio, imágenes y formulario de contacto.
5. **Problemas que tuve y cómo los resolví:** (por confirmar).

---

## Respaldo y reinstalación en otro servidor

El objetivo de este proyecto es poder **respaldar el sitio y reinstalarlo en cualquier servidor**.

**Qué respaldar:**

- Los archivos de WordPress (tema, plugins e imágenes subidas en `wp-content/`).
- La base de datos (páginas, entradas, menús y configuración).

**Cómo respaldo mi sitio:** *(Por confirmar: plugin que usas, por ejemplo BackWPup o tu plugin de migración; dónde guardas el archivo y cada cuánto lo haces.)*

**Cómo lo reinstalo en un servidor nuevo:**

1. **Requisitos del servidor:** PHP 7.2 o superior (recomendado según versión activa de tus plugins), MySQL/MariaDB y WordPress 6.7 o superior *(por confirmar versiones exactas en tu hosting)*.
2. **Instalar WordPress limpio:** (por confirmar cómo lo instalas en el nuevo servidor).
3. **Restaurar el respaldo:** (por confirmar cómo lo cargas con tu plugin).
4. **Ajustar:** enlaces permanentes, URL del sitio, menú y página de inicio.
5. **Probar:** navegar por Inicio, Nosotros, Blog y Contacto, verificar que las imágenes carguen bien y enviar un mensaje de prueba en el formulario de contacto.

**Problemas que tuve y cómo los resolví:** *(Por confirmar.)*

## Plugins instalados

*(Tabla prellenada según `proyecto/decisiones.md`; falta confirmar si todos siguen activos hoy, sus versiones exactas y si agregaste un plugin de respaldo como BackWPup.)*

| Plugin | Para qué lo uso | Gratis o de pago | Versión |
|---|---|---|---|
| [Yoast SEO](https://wordpress.org/plugins/wordpress-seo/) | Optimización SEO, legibilidad, títulos y metadescripciones | Gratis (con versión Premium de pago) | (por confirmar) |
| [Contact Form 7](https://wordpress.org/plugins/contact-form-7/) | Creación del formulario de contacto y envío de cotizaciones por correo | Gratis | (por confirmar) |
| [FooGallery](https://wordpress.org/plugins/foogallery/) | Galerías para mostrar fotografías de instalaciones y pulidos | Gratis (con versión Pro de pago) | (por confirmar) |
| [Site Kit by Google](https://wordpress.org/plugins/google-site-kit/) | Conexión con Google Analytics y Search Console para revisar visitas | Gratis | (por confirmar) |
| [Simple Social Media Share Buttons](https://wordpress.org/plugins/simple-social-buttons/) | Botones para compartir artículos y contenidos en redes sociales | Gratis (con versión Pro de pago) | (por confirmar) |

## Páginas y entradas

- **Páginas en producción:** Inicio, Nosotros, Blog y Contacto *(en la planificación inicial se consideraron 5 páginas incluyendo Preguntas frecuentes y Galería de trabajos, y en el checkpoint se consolidaron en estas 4 secciones)*.
- **Entradas del blog:**
  1. *¿Por qué elegir baldosas micro vibradas y Budnik para renovar tus pisos?*
  2. *Pulido de baldosa: Cómo devolverle el brillo y proteger tus pisos antiguos*
  3. *4 cuidados esenciales después de instalar o pulir tus baldosas*

## Cómo me organicé

Mi plan y mi plan B están en [`decisiones.md`](proyecto/decisiones.md). Durante el avance del proyecto cambié de rumbo respecto a la planificación inicial: pasé de proyectar un tema propio (`Piedra Viva`) a utilizar el tema de bloques **Twenty Twenty-Five**, y reorganicé las páginas en 4 secciones claras (**Inicio**, **Nosotros**, **Blog** y **Contacto**) para lograr un diseño más limpio y funcional.

## Plan de continuidad y rendimiento

- **Plan de continuidad (etapa 2 de mi web):** [`plan-de-continuidad.md`](proyecto/plan-de-continuidad.md)
- **Análisis de rendimiento con Lighthouse:** [`lighthouse.md`](proyecto/lighthouse.md)

## Uso de IA

- Uso de antigravity, gemini y chatgpt para mejora de ideas y busqueda de información. No utilice ia para el diseño del sitio.
