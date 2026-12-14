# Piedra Viva · Sitio WordPress

- **Sitio en producción:** https://piedraviva.gt.tc/
- **Prototipo y diseño propio en Google Stitch:** https://stitch.google.com/projects/9760726042297367018
- **Repositorio de este proyecto (WordPress):** https://github.com/alejandradelgadoa21-rgb/mi_emprendimiento_wp
- **Repo del Parcial 02:** https://github.com/alejandradelgadoa21-rgb/mi-emprendimiento
- **Autor/a:** Alejandra Delgado · Sección 1

## Contexto de la web

**Piedra Viva** es un emprendimiento dedicado a la instalación profesional, vitrificado y pulido de baldosas de alto impacto, con distribución oficial **Budnik** y foco en baldosas microvibradas de alta durabilidad. El sitio está pensado para personas que buscan instalar o restaurar sus pisos con precisión técnica y transparencia en presupuestos, sin sorpresas ni costos ocultos. Cuando un visitante llega a la web, el objetivo es que conozca la propuesta de valor de Piedra Viva, resuelva dudas prácticas en el blog y solicite un presupuesto mediante el botón **Cotizar Ahora** hacia la página de **Contacto**.

## Mi tema

- [x] **Tema / diseño propio:** `Piedra Viva` · diseño propio creado en [Google Stitch](https://stitch.google.com/projects/9760726042297367018)
- [ ] **Tema descargado:** *(no utilizado como tema definitivo; Twenty Twenty-Five solo se probó en etapas intermedias)*

---

## Instrucciones si uso un tema propio

El diseño definitivo del sitio corresponde al diseño propio creado en **Google Stitch** e implementado en WordPress sobre **InfinityFree** (`https://piedraviva.gt.tc/`).

Cómo instalar y dejar operativo el tema/diseño en un WordPress limpio:

1. **Prepara el tema:** descarga o comprime en `.zip` la carpeta del tema propio desde el respaldo del servidor (o desde `proyecto/mi-tema/` cuando esté sincronizada en el repositorio).
2. **Instálalo en WordPress:** entra a **Apariencia > Temas > Añadir nuevo > Subir tema**, selecciona el archivo `.zip` y pulsa **Instalar ahora**.
3. **Actívalo:** pulsa **Activar** sobre el tema de **Piedra Viva**.
4. **Configura la identidad y portada:**
   - En **Ajustes > Generales**, asigna **Título del sitio:** `Piedra Viva`.
   - En **Ajustes > Lectura > Una página estática**, selecciona **Inicio** como página de portada y **Blog** como página de entradas.
5. **Crea el menú:** en **Apariencia > Menús**, agrega las páginas (**Inicio**, **Nosotros**, **Blog**, **Contacto**) y asígnalo a la ubicación **«Menú principal»**.
6. **Instala los plugins necesarios:** instala y activa los plugins listados en la tabla de abajo desde **Plugins > Añadir nuevo**.
7. **Carga páginas y entradas:** crea/importa las 4 páginas principales y las 3 entradas del blog (ver sección *Páginas y entradas*), y configura enlaces permanentes en **Ajustes > Enlaces permanentes > Nombre de la entrada**.

**Qué debe tener el servidor:** WordPress **6.7 o superior** (compatible hasta **7.1.4 / 7.2**), **PHP 7.4 o superior** (recomendado PHP 8.1+ por compatibilidad con plugins como Contact Form 7), base de datos **MySQL 5.7+ o MariaDB 10.3+** y soporte **HTTPS**.

---

## Respaldo y reinstalación en otro servidor

El objetivo de este proyecto es poder **respaldar el sitio y reinstalarlo en cualquier servidor** sin depender de un único hosting gratuito.

**Qué respaldar:**

- **Los archivos de WordPress:** carpeta completa `wp-content/` (tema propio, plugins instalados y archivos/imágenes subidos en `uploads/`). *(No subir `wp-config.php` ni credenciales al repositorio de GitHub.)*
- **La base de datos MySQL/MariaDB:** todas las tablas de WordPress (páginas, entradas, diseño en bloques, menús, usuarios y configuración de plugins).

**Cómo respaldo mi sitio:**

1. **Desde el panel del hosting (Softaculous WordPress Manager en InfinityFree):** ingresar a *Softaculous > WordPress Manager*, seleccionar la instalación de `piedraviva.gt.tc` y ejecutar **Backup** para generar una copia completa (archivos + base de datos). Descargar el archivo comprimido fuera del servidor (al computador local o nube personal).
2. **Desde WordPress (respaldo recomendado en clase con BackWPup):** instalar y ejecutar **BackWPup** (o plugin equivalente de respaldo/migración) para generar un paquete `.zip` con los archivos de `wp-content/` y el volcado `.sql` de la base de datos, descargando una copia externa después de cada cambio importante.

**Cómo lo reinstalo en un servidor nuevo:**

1. **Requisitos del servidor:** servidor web (Apache/Nginx) con **PHP 7.4 / 8.1+**, **MySQL 5.7+ o MariaDB 10.3+**, **WordPress 6.7+**, certificado **SSL (HTTPS)** y al menos **500 MB** de espacio disponible para la etapa actual.
2. **Instalar WordPress limpio:** crear una base de datos vacía en el nuevo servidor e instalar WordPress limpio (manualmente o vía Softaculous).
3. **Restaurar el respaldo:**
   - Subir el contenido respaldado de `wp-content/` (tema, plugins e imágenes) mediante Administrador de archivos o FTP, e importar el archivo `.sql` de la base de datos en **phpMyAdmin** (o restaurar directamente con el paquete de **Softaculous / BackWPup**).
4. **Ajustar configuración tras migrar:**
   - Actualizar las URLs del sitio (`siteurl` y `home`) al nuevo dominio si cambia desde `piedraviva.gt.tc`.
   - En el panel de WordPress, guardar nuevamente **Ajustes > Enlaces permanentes** para regenerar `.htaccess`.
   - Verificar **Ajustes > Generales** (Título del sitio: `Piedra Viva`), **Ajustes > Lectura** (portada estática: `Inicio`; entradas: `Blog`) y **Apariencia > Menús** (`Menú principal`).
5. **Probar:** navegar en móvil y escritorio por **Inicio**, **Nosotros**, **Blog** (sus 3 entradas) y **Contacto**, confirmar que carguen todas las imágenes y la identidad visual de Google Stitch, y enviar un **mensaje de prueba** en el formulario de contacto comprobando que muestre confirmación y llegue al correo configurado.

**Problemas frecuentes y cómo resolverlos:**

- **Errores temporales 500 o 429 en InfinityFree:** esperar unos minutos y reintentar la carga o la copia de seguridad sin interrumpir el proceso.
- **Imágenes o enlaces rotos tras cambiar de dominio:** actualizar las rutas de URL en la base de datos y volver a guardar los **Enlaces permanentes** en WordPress.
- **El formulario no entrega correos en hosting gratuito:** verificar el remitente configurado en Contact Form 7 o conectar **WP Mail SMTP** en un servidor profesional.

## Plugins instalados

| Plugin | Para qué lo uso | Gratis o de pago | Estado / Versión |
|---|---|---|---|
| [Yoast SEO](https://wordpress.org/plugins/wordpress-seo/) | Optimización SEO, legibilidad, títulos y metadescripciones | Gratis (con versión Premium de pago) | Repositorio oficial WP (verificar versión activa en panel) |
| [Contact Form 7](https://wordpress.org/plugins/contact-form-7/) | Creación del formulario de contacto y envío de cotizaciones por correo | Gratis | Repositorio oficial WP (verificar versión activa en panel) |
| [FooGallery](https://wordpress.org/plugins/foogallery/) | Galerías para mostrar fotografías de instalaciones y pulidos | Gratis (con versión Pro de pago) | Repositorio oficial WP (verificar versión activa en panel) |
| [Site Kit by Google](https://wordpress.org/plugins/google-site-kit/) | Conexión con Google Analytics y Search Console para revisar visitas | Gratis | Repositorio oficial WP (verificar versión activa en panel) |
| [Simple Social Media Share Buttons](https://wordpress.org/plugins/simple-social-buttons/) | Botones para compartir artículos y contenidos en redes sociales | Gratis (con versión Pro de pago) | Repositorio oficial WP (verificar versión activa en panel) |

## Páginas y entradas

- **Páginas en producción:** Inicio, Nosotros, Blog y Contacto *(en la planificación inicial se consideraron 5 páginas incluyendo Preguntas frecuentes y Galería de trabajos, y se consolidaron en estas 4 secciones públicas).*
- **Entradas del blog:**
  1. *¿Por qué elegir baldosas micro vibradas y Budnik para renovar tus pisos?*
  2. *Pulido de baldosa: Cómo devolverle el brillo y proteger tus pisos antiguos*
  3. *4 cuidados esenciales después de instalar o pulir tus baldosas*

## Cómo me organicé

Mi planificación inicial, carta Gantt y plan B están documentados en [`decisiones.md`](proyecto/decisiones.md). Durante el desarrollo se evaluó temporalmente Twenty Twenty-Five en pruebas intermedias, pero finalmente se consolidó la web con mi **diseño propio creado en Google Stitch** y publicado en `https://piedraviva.gt.tc/`, organizando el sitio en cuatro secciones claras (**Inicio**, **Nosotros**, **Blog** y **Contacto**).

## Plan de continuidad y rendimiento

- **Plan de continuidad (etapa 2 de mi web):** [`plan-de-continuidad.md`](proyecto/plan-de-continuidad.md)
- **Análisis de rendimiento con Lighthouse:** [`lighthouse.md`](proyecto/lighthouse.md)

## Uso de IA

- **Antigravity, Gemini y ChatGPT:** utilizados como apoyo para mejorar ideas, estructurar la documentación técnica y buscar información. El diseño visual del sitio fue creado directamente en **Google Stitch**.
