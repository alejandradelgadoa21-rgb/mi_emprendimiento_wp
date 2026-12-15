# Piedra Viva · Sitio WordPress

- **Sitio en producción:** https://piedraviva.gt.tc/
- **Entorno de desarrollo local:** `http://piedraviva-local.local` (LocalWP)
- **Prototipo y diseño propio en Google Stitch:** https://stitch.google.com/projects/9760726042297367018
- **Repositorio de este proyecto (WordPress):** https://github.com/alejandradelgadoa21-rgb/mi_emprendimiento_wp
- **Repo del Parcial 02:** https://github.com/alejandradelgadoa21-rgb/mi-emprendimiento
- **Autor/a:** Alejandra Delgado · Sección 1

## Contexto de la web

**Piedra Viva** es un emprendimiento dedicado a la instalación profesional, vitrificado y pulido de baldosas de alto impacto, con distribución oficial **Budnik** y foco en baldosas microvibradas de alta durabilidad. El sitio está pensado para personas que buscan instalar o restaurar sus pisos con precisión técnica y transparencia en presupuestos, sin sorpresas ni costos ocultos. Cuando un visitante llega a la web, el objetivo es que conozca la propuesta de valor de Piedra Viva, explore los servicios, catálogo y galería de trabajos, y solicite un presupuesto directamente desde la página de **Contacto** (`/contacto/`).

## Mi tema

- [x] **Tema / diseño propio:** `Piedra Viva` · diseño propio creado en [Google Stitch](https://stitch.google.com/projects/9760726042297367018) e implementado con bloques nativos de WordPress.
- [ ] **Tema descargado:** *(no utilizado como tema definitivo; Twenty Twenty-Five solo se utilizó como base estructural limpia).*

---

## Entorno Local y Evidencias (LocalWP)

Para validar la portabilidad del proyecto fuera del hosting gratuito, se realizó la migración y despliegue completo en **LocalWP** bajo la siguiente configuración de servidor:

- **Dominio local:** `piedraviva-local.local`
- **Servidor Web:** Apache
- **Versión de PHP:** 8.2.29
- **Base de Datos:** MySQL 8.4.0
- **Versión de WordPress:** 7.2

### Capturas de evidencia del funcionamiento local

#### 1. Configuración del servidor en LocalWP (Apache)
![Entorno LocalWP](proyecto/evidencias/01-entorno-localwp.png)

#### 2. Página de Inicio ('piedraviva-local.local')
![Portada Piedra Viva](proyecto/evidencias/02-portada-local.png)

#### 3. Página de Contacto ('piedraviva-local.local/contacto/')
![Contacto Piedra Viva](proyecto/evidencias/03-contacto-local.png)

#### 4. Sitio en Producción ('https://piedraviva.gt.tc/')
![Sitio en Producción](proyecto/evidencias/04-produccion.png)
---

## Instrucciones si uso un tema propio

El diseño definitivo del sitio corresponde al diseño propio creado en **Google Stitch** e implementado en WordPress sobre **InfinityFree** (`https://piedraviva.gt.tc/`) y validado en **LocalWP** (`http://piedraviva-local.local`).

Cómo instalar y dejar operativo el tema/diseño en un WordPress limpio:

1. **Prepara el tema:** descarga o comprime en `.zip` la carpeta del tema propio desde el respaldo del servidor (o desde `proyecto/mi-tema/` cuando esté sincronizada en el repositorio).
2. **Instálalo en WordPress:** entra a **Apariencia > Temas > Añadir nuevo > Subir tema**, selecciona el archivo `.zip` y pulsa **Instalar ahora**.
3. **Actívalo:** pulsa **Activar** sobre el tema de **Piedra Viva**.
4. **Configura la identidad y portada:**
   - En **Ajustes > Generales**, asigna **Título del sitio:** `Piedra Viva`.
   - En **Ajustes > Lectura > Una página estática**, selecciona **Inicio** como página de portada.
5. **Crea el menú:** en **Apariencia > Menús** (o Editor del Sitio), configura las secciones públicas (**Inicio**, **Servicios**, **Catálogo**, **Galería**, **Contacto**) y asígnalo como menú principal.
6. **Instala los plugins necesarios:** instala y activa los plugins listados en la tabla de abajo desde **Plugins > Añadir nuevo**.
7. **Configura enlaces permanentes:** ve a **Ajustes > Enlaces permanentes > Nombre de la entrada** y guarda cambios para habilitar URLs limpias (como `/contacto/`).

**Qué debe tener el servidor:** WordPress **6.7 o superior** (validado en **7.2**), servidor web **Apache** (o Nginx), **PHP 7.4 o superior** (validado en **PHP 8.2.29**), base de datos **MySQL 5.7+ o MariaDB 10.3+** (validado en **MySQL 8.4.0**) y soporte **HTTPS**.

---

## Respaldo y reinstalación en otro servidor

El objetivo de este proyecto es poder **respaldar el sitio y reinstalarlo en cualquier servidor** sin depender de un único hosting gratuito.

**Qué respaldar:**

- **Los archivos de WordPress:** carpeta completa `wp-content/` (tema, plugins instalados y archivos/imágenes subidos en `uploads/`). *(No subir `wp-config.php` ni credenciales al repositorio de GitHub.)*
- **La base de datos MySQL/MariaDB:** todas las tablas de WordPress (páginas, entradas, diseño en bloques, menús, usuarios y configuración de plugins).
- **Paquete integral de migración:** archivo `.wpress` generado mediante **All-in-One WP Migration** (`piedraviva-gt-tc-20261215-065719-p3pkazgobco9.wpress` del entorno de producción y `piedraviva-local-local-20261215-074851-wnuf2et668x4.wpress` de la versión final en local).

**Cómo respaldo mi sitio:**

1. **Desde WordPress (All-in-One WP Migration — método ejecutado):** ingresar a **All-in-One WP Migration > Exportar > Exportar a > Archivo** para generar un paquete único `.wpress` con toda la base de datos, medios, temas y plugins, y descargarlo localmente.
2. **Desde el panel del hosting (Softaculous WordPress Manager en InfinityFree):** ingresar a *Softaculous > WordPress Manager*, seleccionar la instalación de `piedraviva.gt.tc` y ejecutar **Backup** para generar una copia completa externa.

**Cómo lo reinstalo en un servidor nuevo:**

1. **Requisitos del servidor:** servidor web (**Apache**) con **PHP 8.2+**, **MySQL 8.0+ / MariaDB 10.3+**, **WordPress 6.7+**, certificado **SSL (HTTPS)** y al menos **500 MB** de espacio disponible.
2. **Instalar WordPress limpio:** crear una base de datos vacía en el nuevo servidor (o crear un nuevo sitio en **LocalWP** con Apache) e instalar WordPress limpio.
3. **Restaurar el respaldo:**
   - Instalar el plugin **All-in-One WP Migration**, ir a **All-in-One WP Migration > Importar** y cargar el archivo `.wpress` respaldado (o bien subir `wp-content/` e importar el `.sql` mediante **phpMyAdmin**).
4. **Ajustar configuración tras migrar:**
   - Verificar que las URLs (`siteurl` y `home`) apunten al dominio destino (All-in-One WP Migration realiza este reemplazo automáticamente).
   - En el panel de WordPress, guardar nuevamente **Ajustes > Enlaces permanentes** para regenerar `.htaccess` en Apache.
   - Verificar **Ajustes > Generales** (Título del sitio: `Piedra Viva`), **Ajustes > Lectura** (portada estática: `Inicio`) y la navegación principal.
5. **Probar:** navegar en móvil y escritorio por **Inicio**, **Servicios**, **Catálogo**, **Galería** y **Contacto** (`/contacto/`), confirmar que carguen todas las imágenes y la identidad visual de Google Stitch, y verificar los enlaces directos de cotización y WhatsApp.

**Problemas frecuentes y cómo resolverlos:**

- **Errores temporales 500 o 429 en InfinityFree:** esperar unos minutos y reintentar la carga o la copia de seguridad sin interrumpir el proceso.
- **Imágenes o enlaces rotos tras cambiar de dominio:** actualizar las rutas de URL en la base de datos y volver a guardar los **Enlaces permanentes** en WordPress para regenerar el archivo `.htaccess`.
- **Límite de tamaño de subida al importar respaldos:** configurar `upload_max_filesize` y `post_max_size` en PHP o utilizar la extensión de importación de archivos en entorno local.

## Plugins instalados

| Plugin | Para qué lo uso | Gratis o de pago | Estado / Versión |
|---|---|---|---|
| [All-in-One WP Migration](https://wordpress.org/plugins/all-in-one-wp-migration/) | Exportación e importación completa del sitio (`.wpress`) entre producción y LocalWP | Gratis (con extensión de pago) | Activo — usado para respaldo y migración |
| [Yoast SEO](https://wordpress.org/plugins/wordpress-seo/) | Optimización SEO, legibilidad, títulos y metadescripciones | Gratis (con versión Premium de pago) | Repositorio oficial WP |
| [Contact Form 7](https://wordpress.org/plugins/contact-form-7/) | Creación de formularios de contacto y envío de cotizaciones por correo | Gratis | Repositorio oficial WP |
| [FooGallery](https://wordpress.org/plugins/foogallery/) | Galerías para mostrar fotografías de instalaciones y pulidos | Gratis (con versión Pro de pago) | Repositorio oficial WP |
| [Site Kit by Google](https://wordpress.org/plugins/google-site-kit/) | Conexión con Google Analytics y Search Console para revisar visitas | Gratis | Repositorio oficial WP |
| [Simple Social Media Share Buttons](https://wordpress.org/plugins/simple-social-buttons/) | Botones para compartir contenidos en redes sociales | Gratis (con versión Pro de pago) | Repositorio oficial WP |

## Páginas y arquitectura del sitio

- **Páginas públicas consolidadas:**
  1. **Inicio (`/`)**: Propuesta de valor, sellos de garantía (*Distribuidor Oficial Budnik*, *Trabajos Garantizados*) y accesos rápidos.
  2. **Servicios (`/servicios/`)**: Detalle técnico de instalación profesional, pulido diamantado y vitrificado de pisos.
  3. **Catálogo (`/catalogo/`)**: Muestrario de baldosas microvibradas y línea oficial Budnik.
  4. **Galería (`/galeria/`)**: Registro visual de proyectos terminados y acabados espejo.
  5. **Contacto (`/contacto/`)**: Canales directos (WhatsApp/Teléfono `+56 9 7753 5899`, correo `contacto@piedraviva.gt.tc`, horario de atención) y solicitud de evaluación en obra.

## Cómo me organicé

Mi planificación inicial, carta Gantt y plan B están documentados en [`decisiones.md`](proyecto/decisiones.md). Durante el desarrollo se evaluó temporalmente Twenty Twenty-Five en pruebas intermedias, pero finalmente se consolidó la web con mi **diseño propio creado en Google Stitch**, publicado en `https://piedraviva.gt.tc/` y validado localmente en `http://piedraviva-local.local` (Apache), organizando el sitio en cinco secciones claras (**Inicio**, **Servicios**, **Catálogo**, **Galería** y **Contacto**).

## Plan de continuidad y rendimiento

- **Plan de continuidad (etapa 2 de mi web):** [`plan-de-continuidad.md`](proyecto/plan-de-continuidad.md)
- **Análisis de rendimiento con Lighthouse:** [`lighthouse.md`](proyecto/lighthouse.md)

## Uso de IA

- **Antigravity, Gemini y ChatGPT:** utilizados como apoyo para mejorar ideas, depurar la migración local en LocalWP, estructurar la documentación técnica y redactar bloques de contenido. El diseño visual del sitio fue creado directamente en **Google Stitch**.
-
