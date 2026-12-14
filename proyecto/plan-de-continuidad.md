# Plan de continuidad · Etapa 2 de mi sitio

**Emprendimiento:** Piedra Viva
**Sitio de la etapa 1:** https://piedraviva.gt.tc/
**Fecha:** 14 de diciembre de 2026

## 1. Qué quedó fuera de la etapa 1 y por qué (3 pts)

| Funcionalidad | Por qué quedó fuera (tiempo, recursos, costo, conocimientos) | Qué aporta a mi emprendimiento |
|---|---|---|
| **Catálogo de productos y fichas técnicas con filtros** (baldosas microvibradas y línea Budnik) | **Tiempo y alcance:** en la etapa 1 se priorizó lanzar la identidad del sitio, el home propio, el blog técnico y el formulario de cotización. | Permite a clientes y arquitectos comparar medidas, colores, terminaciones y usos antes de solicitar una cotización. |
| **Tienda online con carrito de compras y pasarela de pago** | **Costo, tiempo y recursos:** requiere configurar WooCommerce, pasarela de pago (comisiones y validación comercial), cálculo de despacho por peso/m² y un servidor más robusto que el hosting gratuito. | Habilita la venta directa de baldosas, selladores y productos de mantención sin depender solo de cotizaciones manuales. |
| **Solicitud formal de muestras físicas y agendamiento de visitas técnicas / obras** | **Tiempo y conocimientos:** requiere flujos con calendario en línea, disponibilidad horaria y confirmaciones automáticas por correo/WhatsApp. | Ordena la agenda de evaluaciones en terreno y mejora la tasa de conversión hacia presupuestos cerrados. |
| **Galería comparativa avanzada ("antes y después" de pulido y vitrificado)** | **Tiempo:** se dejó fuera para consolidar primero las 4 páginas principales y los 3 artículos informativos del blog. | Genera mayor confianza visual demostrando la calidad de las terminaciones en obras reales. |

## 2. Recursos que necesito (2 pts)

| Funcionalidad | Plugin o herramienta | Gratis o de pago | Costo aproximado | Qué tendría que aprender |
|---|---|---|---|---|
| **Tienda, catálogo y carrito** | **WooCommerce** + pasarela de pago (**Mercado Pago** o **Transbank Webpay**) | Gratis (WooCommerce base); pasarela con comisión por venta | USD 0 fijo + ~2,95% a 3,5% aprox. por transacción | Configurar productos variables (por m² o caja), zonas de envío por peso/región e impuestos. |
| **Filtros de catálogo** | **Filter Everything** o **YITH WooCommerce Ajax Product Filter** | Gratis (con versión Pro de pago) | USD 0 (básico) / ~USD 49–80 al año (Pro) | Crear atributos y taxonomías (formato, línea Budnik, interior/exterior, acabado). |
| **Agendamiento de visitas y solicitud de muestras** | **Simply Schedule Appointments** o **Amelia** | Gratis (versión limitada) / Pro de pago | USD 0 (básico) / ~USD 79–99 al año (Pro) | Sincronización con Google Calendar, bloques horarios y notificaciones automáticas. |
| **Optimización, caché y SMTP confiable** | **WP Mail SMTP** + **LiteSpeed Cache** / **Smush** | Gratis (con planes Pro opcionales) | USD 0 | Configurar envío SMTP autenticado para que los correos de pedidos y citas no caigan en spam. |

**Servidor:** Para la etapa 2 sería necesario migrar desde el hosting gratuito de **InfinityFree** hacia un **hosting compartido profesional o VPS básico** con discos SSD/NVMe, **PHP 8.1 o superior**, base de datos **MySQL/MariaDB** sin restricciones estrictas de procesos simultáneos, al menos **10 GB de almacenamiento** para fotografías de catálogo, **certificado SSL automático**, copias de seguridad diarias automáticas y cuentas de correo corporativo (`contacto@piedraviva.cl` con dominio propio `.cl`). Costo estimado: **USD 5 a 10 mensuales** por el hosting más dominio `.cl` anual (~CLP 10.000–12.000/año).

## 3. Priorización y cronograma (2 pts)

| Prioridad | Qué hago | Cuándo (mes o semana) | Resultado esperado |
|---|---|---|---|
| **1** | **Migración a dominio `.cl` y hosting profesional + configuración SMTP y respaldo automático** | Mes 1 (semanas 1–2) | Sitio estable, rápido, con SSL definitivo y correos de cotización 100% confiables. |
| **2** | **Galería de proyectos realizados ("antes y después") + formulario ampliado para solicitud de muestras y visitas** | Mes 1 (semanas 3–4) | Mayor conversión de visitantes a visitas técnicas agendadas y solicitudes de muestras. |
| **3** | **Catálogo de baldosas microvibradas y línea Budnik con fichas técnicas y filtros (sin pago online aún)** | Mes 2 (semanas 5–8) | Vitrina completa de productos donde el cliente filtra modelos y cotiza el código exacto. |
| **4** | **Activación de carrito de compras, cálculo de despacho y pasarela de pago con WooCommerce** | Mes 3 (semanas 9–12) | Tienda funcional en producción para compra directa de productos y kits de cuidado. |

## 4. Riesgos y mitigación (1 pt)

| Riesgo | Qué haría | Cuándo se activa |
|---|---|---|
| **El hosting gratuito colapsa o da errores 500/429 al instalar WooCommerce** | Realizar primero la migración al hosting profesional (Prioridad 1) y probar WooCommerce en un entorno de pruebas antes de publicarlo. | Antes de instalar WooCommerce o si aumentan los errores de servidor. |
| **Los correos de pedidos, citas o contacto no llegan o caen en spam** | Configurar **WP Mail SMTP** conectado a un correo corporativo o proveedor SMTP dedicado y mantener botón directo a WhatsApp como respaldo. | Si una prueba de envío falla o demora más de 5 minutos en llegar. |
| **Las imágenes del catálogo ralentizan el sitio en móviles** | Comprimir todas las fotos antes de subirlas, usar formato **WebP** y activar carga diferida (*lazy loading*) + caché. | Si Lighthouse en móvil baja de 65 puntos en Rendimiento tras cargar el catálogo. |
| **El presupuesto no alcanza para plugins Pro en el arranque** | Iniciar con las versiones gratuitas de WooCommerce, filtros básicos y formularios, invirtiendo solo cuando las ventas o cotizaciones validen la demanda. | Al revisar costos antes de iniciar la Prioridad 3. |
