# Decisiones de mi sitio

**Emprendimiento:** Piedra Viva
**Fecha:** 04/10/2026 · **Última corrección:** 14/12/2026

## 1. Plugins

Los plugins seleccionados permiten mejorar la visibilidad de Piedra Viva, facilitar el contacto con los clientes, mostrar trabajos realizados y analizar las visitas del sitio.

| Funcionalidad | Plugin | Precio | Qué incluye la versión gratuita | Compatibilidad WordPress | Tema propio | Enlace |
|---|---|---|---|---|---|---|
| Optimización SEO | Yoast SEO | Gratis y versión Premium de pago | Análisis SEO, legibilidad, títulos y metadescripciones. | Probado hasta WP 7.1.4 · Requiere PHP 7.4+ | Sí | https://wordpress.org/plugins/wordpress-seo/ |
| Formulario de contacto | Contact Form 7 | Gratis | Creación de formularios y envío de consultas por correo. | Probado hasta WP 7.1.4 · Requiere PHP 8.3+ | Sí | https://wordpress.org/plugins/contact-form-7/ |
| Galería de fotografías | FooGallery | Gratis y versión Pro de pago | Permite crear galerías y mostrar fotografías de instalaciones y pulidos. | Probado hasta WP 7.1.4 · Requiere PHP 7.0+ | Sí | https://wordpress.org/plugins/foogallery/ |
| Estadísticas del sitio | Site Kit by Google | Gratis | Permite conectar Google Analytics y Search Console para revisar visitas y rendimiento. | Probado hasta WP 7.1.4 · Requiere PHP 7.4+ | Sí | https://wordpress.org/plugins/google-site-kit/ |
| Compartir contenido en redes sociales | Simple Social Media Share Buttons | Gratis y versión Pro de pago | Permite incorporar botones para compartir artículos y contenidos. | Probado hasta WP 7.1.4 · Requiere PHP 7.1+ | Sí | https://wordpress.org/plugins/simple-social-buttons/ |

## 2. Páginas de la fase 1

| Página | Justificación |
|---|---|
| Inicio | Presenta Piedra Viva, sus servicios y propuesta de valor. |
| Contacto | Permite solicitar cotizaciones de instalación, pulido y materiales. |
| Blog | Entrega consejos e información técnica sobre baldosas y sus cuidados. |
| Preguntas frecuentes | Resuelve dudas habituales de los clientes sobre los servicios. |
| Galería de trabajos | Muestra fotografías de instalaciones y pulidos realizados para generar confianza. |

### Páginas para una fase posterior

Tienda, catálogo de productos, fichas de productos, filtros, carrito de compras, proceso de pago, solicitud de muestras y agendamiento de obras.

## 3. Plan del tema

**Nombre del tema:** Piedra Viva.

**Tipo de tema:** Custom (diseño y tema propio).

**Justificación:** Utilizar un diseño propio creado en **Google Stitch** y adaptado a WordPress para representar fielmente la identidad visual de Piedra Viva y mantener una imagen coherente con el emprendimiento.

### Carta Gantt

| Actividad | Inicio | Término |
|---|---|---|
| Identidad visual | 5 noviembre | 8 noviembre |
| Construcción de Home | 9 noviembre | 12 noviembre |
| Construcción de páginas interiores | 13 noviembre | 17 noviembre |
| Instalación y configuración de plugins | 14 noviembre | 18 noviembre |
| CHECKPOINT | 18 noviembre | 18 noviembre |
| Ajustes y pruebas finales | 19 noviembre | 24 noviembre |
| ENTREGA FINAL | 25 noviembre | 25 noviembre |

## 4. Plan B

| Riesgo | Solución | Cuándo se activa |
|---|---|---|
| El tema propio presenta errores o deja el sitio en blanco. | Volver al último commit que funcionaba y revisar el código. Si no se soluciona, utilizar temporalmente un tema descargado. | Si aparece una pantalla en blanco o errores; máximo el 11 de noviembre. |
| Un plugin no funciona correctamente. | Desactivarlo y buscar una alternativa compatible con WordPress. | Al instalarlo si presenta errores. |
| El formulario de contacto no envía los mensajes. | Revisar la configuración del correo y utilizar WhatsApp como alternativa de contacto. | Antes del checkpoint del 18 de noviembre. |
| Las fotografías hacen que el sitio cargue lentamente. | Comprimir las imágenes y optimizar la galería. | Si las fotografías demoran en cargar o no se visualizan correctamente en celulares. |

---

## 5. Datos del sitio publicado (estado final)

* **URL pública definitiva:** https://piedraviva.gt.tc/ *(en una etapa previa se probó en `https://piedraviva.freepage.cc/`)*
* **Prototipo y diseño propio en Google Stitch:** https://stitch.google.com/projects/9760726042297367018
* **Diseño / tema definitivo:** **Diseño propio de Piedra Viva creado en Google Stitch** (no se utilizó **Twenty Twenty-Five** como tema definitivo; únicamente se evaluó en pruebas intermedias antes de consolidar el diseño propio).

---

## 6. Cambios realizados y consolidación respecto a entregas anteriores

Para alinear el sitio publicado en WordPress con la identidad comercial real de **Piedra Viva**, se consolidaron los siguientes cambios:

1. **Adopción definitiva del diseño propio de Google Stitch:** Aunque en pruebas intermedias se evaluó el tema **Twenty Twenty-Five**, finalmente se descartó como tema definitivo y se trabajó directamente con el **diseño propio creado en Google Stitch**, logrando reflejar la identidad visual, tipografía, insignias de confianza (*Distribuidor Oficial Budnik* y *Trabajos Garantizados*) y estructura comercial propia de la marca.
2. **Actualización de dominio en InfinityFree:** El sitio en producción quedó publicado en `https://piedraviva.gt.tc/`.
3. **Estructura de páginas públicas:** Se organizó el sitio en cuatro secciones públicas claras (**Inicio**, **Nosotros**, **Blog** y **Contacto**), dejando páginas como tienda, catálogo interactivo, filtros, carrito, agendamiento de obras y solicitud de muestras documentadas para la Etapa 2 en [`plan-de-continuidad.md`](plan-de-continuidad.md).
4. **Optimización de textos y llamados a la acción:**
   * En **Inicio**, se implementó el titular *"Pisos impecables que transforman tus espacios"* enfocado en la *instalación profesional, vitrificado y pulido de baldosas de alto impacto y distribución oficial Budnik*, con transparencia total en presupuestos técnicos y el botón de llamado a la acción **Cotizar Ahora** dirigido a **Contacto** (`https://piedraviva.gt.tc/contacto/`).
   * En **Nosotros**, se detallaron los diferenciales técnicos del servicio, destacando la experiencia en obra y el trabajo especializado con baldosas microvibradas y líneas reconocidas como **Budnik**.
5. **Implementación y poblamiento del Blog:** Se configuró la página **Blog** como vitrina dinámica de publicaciones y se redactaron e ilustraron **3 entradas informativas** con sus respectivas imágenes destacadas:
   * *¿Por qué elegir baldosas micro vibradas y Budnik para renovar tus pisos?*
   * *Pulido de baldosa: Cómo devolverle el brillo y proteger tus pisos antiguos*
   * *4 cuidados esenciales después de instalar o pulir tus baldosas*

---

## 7. Decisión de continuidad del proyecto

Se decide **continuar** con el desarrollo del sitio web de **Piedra Viva** sobre WordPress. La plataforma permite mantener el diseño propio de la marca, publicar nuevos consejos de mantenimiento en el blog para atraer clientes por búsqueda orgánica y centralizar las solicitudes de presupuesto en **Contacto**, proyectando el crecimiento hacia catálogo, agendamiento y venta online según lo detallado en [`plan-de-continuidad.md`](plan-de-continuidad.md) y el análisis de rendimiento en [`lighthouse.md`](lighthouse.md).
