# Análisis de rendimiento con Lighthouse

**Sitio analizado:** https://piedraviva.gt.tc/
**Herramienta:** PageSpeed Insights (Lighthouse)
**Dispositivo:** móvil (con referencia adicional en ordenador)
**Fecha del análisis:** 14 de diciembre de 2026

## 1. Resultados (1 pt)

| Categoría | Puntaje móvil (0 a 100) | Puntaje ordenador (referencia) |
|---|---|---|
| Rendimiento | 73 | 77 |
| Accesibilidad | 91 | 87 |
| Buenas prácticas *(Prácticas recomendadas)* | 100 | 100 |
| SEO | 85 | 85 |

*(Adicional reportado por PageSpeed Insights: **Navegación agéntica 2/2** tanto en móvil como en ordenador.)*

**Evidencia:**
- Enlace al informe en PageSpeed Insights: <https://pagespeed.web.dev/analysis/https-piedraviva-gt-tc/31nvisljnb4uh0w4txqiyi?form_factor=desktop>
- Captura en móvil:

![Resultado PageSpeed Insights móvil de Piedra Viva](evidencias/lighthouse-movil.png)

- Captura en ordenador:

![Resultado PageSpeed Insights ordenador de Piedra Viva](evidencias/lighthouse-escritorio.jpg)

## 2. Análisis (1 pt)

- **Qué significan mis puntajes:**
  - **Rendimiento (73/100 en móvil):** mide qué tan rápido carga el contenido principal y responde la página en una conexión móvil simulada. Obtener 73 es un resultado aceptable (rango medio-naranja) considerando que el sitio está alojado en un hosting gratuito compartido.
  - **Accesibilidad (91/100 en móvil):** evalúa si cualquier persona —incluyendo quienes usan lectores de pantalla o tienen dificultades visuales— puede navegar e interpretar el sitio (contrastes, etiquetas, textos alternativos). Superar los 90 puntos indica una buena base estructural.
  - **Buenas prácticas (100/100):** verifica seguridad básica (uso de HTTPS, ausencia de librerías obsoletas o errores en consola y proporciones correctas de imagen). Alcanzar 100 demuestra que el sitio cumple correctamente estos estándares técnicos.
  - **SEO (85/100):** revisa que los buscadores puedan rastrear e indexar bien la página (títulos, meta descripciones, enlaces descriptivos y adaptación móvil). Es un buen puntaje inicial, pero con margen claro de mejora.

- **Mi mejor categoría y por qué:** **Buenas prácticas (100/100)** en ambos dispositivos (y **Accesibilidad con 91/100** en móvil), porque el sitio carga bajo **HTTPS** (`https://piedraviva.gt.tc/`), mantiene una estructura limpia basada en el diseño propio creado en Google Stitch y no presenta errores técnicos críticos en el navegador.

- **Mi categoría más débil y por qué:** **Rendimiento (73/100 en móvil y 77/100 en ordenador)**. El principal factor es la infraestructura gratuita de InfinityFree, que presenta mayor tiempo de respuesta inicial del servidor (TTFB) y límites de caché/compresión, sumado a la carga de estilos, fuentes web e imágenes dentro de WordPress.

- **Problemas que encontré en el informe:**
  1. **Tiempo de respuesta y carga inicial en móvil:** afecta el puntaje de Rendimiento (73), especialmente por recursos CSS/fuentes y las limitaciones propias del servidor gratuito.
  2. **Oportunidades de SEO (85/100) y marca en cabecera:** en la vista previa capturada por PageSpeed Insights se aprecia el texto genérico `MyBlog` / `My Blog` en la barra superior antes del bloque principal de **Piedra Viva**, además de margen para afinar meta descripciones, títulos SEO y textos alternativos (`alt`).
  3. **Baja leve de Accesibilidad en ordenador (87 frente a 91 en móvil):** sugiere revisar contrastes puntuales en botones/insignias, tamaño de enlaces en el menú superior y jerarquía secuencial de encabezados.

## 3. Mejoras (1 pt)

| Mejora | Qué problema resuelve | ¿Aplicada o propuesta? | Resultado (si la aplicaste) |
|---|---|---|---|
| **1. Corregir el título del sitio en WordPress y completar metadatos en Yoast SEO** | Elimina el texto residual `MyBlog` en la cabecera/pestaña y optimiza título SEO, meta descripción y atributos `alt` de imágenes para subir el puntaje de SEO (85). | Propuesta | Pendiente de medir tras el ajuste en el panel de WordPress. |
| **2. Optimizar y convertir imágenes a WebP con dimensiones ajustadas** | Reduce el peso de las fotografías de baldosas y servicios, mejorando la velocidad de carga visual (LCP) y el Rendimiento en móvil (73). | Propuesta | Pendiente de aplicar y re-evaluar en PageSpeed Insights. |
| **3. Activar caché de páginas y minificación de CSS/JS** | Compensa la latencia del servidor compartido de InfinityFree y reduce recursos que bloquean el renderizado inicial. | Propuesta | Pendiente de configurar plugin de caché compatible. |
| **4. Ajustar contraste de insignias/botones y jerarquía de encabezados** | Corrige la diferencia de Accesibilidad entre móvil (91) y escritorio (87) para mantener ambas vistas sobre 90. | Propuesta | Pendiente de ajuste en estilos y re-análisis. |

> No se evalúa que saques un puntaje alto, sino que entiendas qué mide Lighthouse y qué harías para mejorar. Se reconoce que los límites del hosting gratuito de InfinityFree influyen directamente en el rendimiento inicial del servidor.
