---
title: Comercio agéntico: cómo preparar tu tienda para la IA
description: Comercio agéntico: cómo investigan y compran los agentes de IA, qué anunciaron Google, OpenAI y Adobe y cómo preparar catálogo, sitio y medición.
slug: comercio-agentico-como-preparar-tu-tienda
date: 2026-12-21
updated: 2026-12-21
category: ia
summary: El comercio agéntico es la compra en la que un agente de IA ayuda a investigar, comparar y, a veces, cerrar el pedido por la persona. Para prepararte, empieza por datos de producto correctos, un sitio que los agentes puedan recorrer y una medición separada de ese tráfico. El pago dentro de los asistentes todavía depende del país y de programas concretos.
---

**El comercio agéntico es una forma de comprar en la que un agente de IA ayuda al consumidor a investigar, comparar y, en algunos casos, completar el pedido en su nombre.** La tienda sigue ahí, pero parte de las visitas y de las decisiones pasa por un software.

El tema tomó fuerza en esta temporada navideña. El 16 de diciembre de 2026, Adobe anunció herramientas para que las marcas atiendan y vendan a agentes personales de IA. Google y OpenAI ya habían publicado sus propios caminos durante el año. Esta guía separa lo que puedes hacer ahora de lo que todavía no está abierto a todos.

## ¿En qué se diferencia del comercio electrónico tradicional?

| | Comercio tradicional | Comercio agéntico |
|---|---|---|
| Quién navega | La persona | La persona y un agente de IA |
| Descubrimiento | Búsqueda, anuncios, redes | También conversaciones con asistentes |
| Qué pesa en la elección | Página, marca, precio, prueba social | También datos completos y estructurados que el agente pueda leer |
| Dónde se paga | En tu sitio o app | En tu sitio o, en programas concretos, dentro del asistente |

La tabla es un resumen para planificar. En la práctica, los dos modelos van a convivir.

## ¿Qué anunciaron Google, OpenAI y Adobe?

**Google.** En enero de 2026 presentó el Universal Commerce Protocol (UCP), un estándar abierto que va desde el descubrimiento hasta la posventa. Permite un botón de compra en fichas elegibles del Modo IA del buscador y de Gemini, con pago por Google Pay, y el minorista sigue siendo el vendedor oficial. Según la ayuda de Merchant Center, la función está limitada a comercios seleccionados, con incorporación gradual, y el artículo aplica a Estados Unidos, Canadá y Australia. En mayo, Google indicó que el Reino Unido llegaría después. En las páginas de Google consultadas para este texto no aparece España ni un país de América Latina entre los mercados del pago. Confirma la situación actual antes de planificar.

**OpenAI.** En marzo de 2026 la empresa señaló que la primera versión de Instant Checkout, la compra dentro de ChatGPT, no ofrecía suficiente flexibilidad. Los comercios pueden usar su propio proceso de pago y el foco pasó al descubrimiento de productos. El Agentic Commerce Protocol (ACP) permite que los comercios envíen catálogos y promociones que aparecen en ChatGPT.

**Adobe.** El anuncio de diciembre incluye medir el tráfico de agentes, encontrar puntos de fricción en el sitio y un Commerce Business Agent que identifica agentes y adapta la experiencia. El comunicado no informa precios ni fechas de disponibilidad. Es un proveedor hablando de sus propios productos.

En el mismo texto, Adobe publica datos de las ofertas en Estados Unidos: en el Cyber Monday, el tráfico desde herramientas con modelos de lenguaje creció un 91% interanual y convirtió un 72% más que los canales sin IA. La empresa también señala que una de cada diez páginas de comercio visitadas por un agente dio error. Son cifras del comercio estadounidense medidas por la propia Adobe, así que no las traslades a tu mercado.

## ¿Cómo preparar la tienda para los agentes de IA?

1. **Corrige los datos de producto.** Nombre, descripción, precio, stock, variantes e identificadores deben ser correctos y coincidir en el sitio y en los feeds.
2. **Mantén estable el identificador.** La documentación de OpenAI pide que el `item_id` de cada producto no cambie entre actualizaciones.
3. **Responde preguntas reales en el catálogo.** Google añadió atributos conversacionales a Merchant Center, como preguntas y respuestas, documentos del producto y artículos relacionados. Según la ayuda oficial, son opcionales y no afectan la aprobación de los productos existentes.
4. **Trata el feed como escaparate, no como caja.** El feed informa el catálogo, pero no actualiza carritos ni confirma compras. Tu sitio debe validar la oferta vigente cuando el cliente actúe.
5. **Recorre el camino como lo haría un agente.** Pide a un asistente que encuentre un producto tuyo, compare opciones e informe plazos y devoluciones. Anota dónde se equivoca o se traba.
6. **Escribe las políticas en texto claro.** Envío, plazos, devoluciones y garantía escondidos en imágenes o ventanas emergentes son más difíciles de leer para cualquier sistema, y también para las personas.
7. **Define las reglas comerciales antes de integrar.** Decide qué productos, precios y promociones puede ver un agente y cuáles quedan solo en tu canal.

Si vendes con una plataforma de comercio electrónico, pregunta a tu proveedor qué viene ya resuelto. OpenAI afirma, por ejemplo, que los datos de producto de los comercios en Shopify llegan a ChatGPT mediante Shopify Catalog, sin trabajo adicional.

## ¿Qué hacer primero si el pago no está disponible en tu país?

El trabajo de base no depende de la geografía: catálogo limpio, sitio sin errores, políticas legibles y medición. Mejora la tienda para las personas, los buscadores y los asistentes. El pago dentro del asistente puede quedar en seguimiento, con un responsable que revise los anuncios oficiales cada trimestre.

Para que te encuentren y te citen en las respuestas, repasa lo básico de [SEO, AEO y GEO](/es/articulos/seo-aeo-geo-diferencia-por-donde-empezar/).

## Errores comunes

- Empezar por la integración de pago antes de arreglar el catálogo.
- Tener un precio en el feed y otro en la página.
- Bloquear bots y agentes sin saber cuáles traen ventas y cuáles solo consumen recursos.
- Copiar estadísticas de otro mercado para justificar inversión.
- Dejar el tema solo en TI o solo en marketing. Catálogo, precio, atención y datos cruzan varias áreas.

## ¿Cómo saber si está funcionando?

Sigue cuatro cosas: errores y diferencias en el feed, visitas desde asistentes, conversión de esas visitas frente a otros canales y consultas de atención por información errónea dada por una IA. En tu analítica, agrupa los asistentes en un canal propio, como explico en [tráfico de IA en GA4](/es/articulos/trafico-de-ia-en-ga4-como-medir/). Parte de esas visitas llega sin origen identificable, así que la cifra es un mínimo.

## Preguntas frecuentes

:::faq
Q: ¿El comercio agéntico es lo mismo que tener un chatbot en la tienda?
A: No. El chatbot de la tienda responde dentro de tu canal. En el comercio agéntico, un agente elegido por el comprador también investiga y compara, muchas veces fuera de tu sitio. La marca puede además tener su propio agente para conversar con él.

Q: ¿Cualquier tienda puede vender ya dentro de ChatGPT o Gemini?
A: No. El pago con UCP de Google está limitado a comercios seleccionados en mercados concretos, y OpenAI puso el foco en el descubrimiento de productos, con el pago propio del comercio. Revisa las páginas oficiales antes de decidir.

Q: ¿Tengo que adoptar UCP y ACP ahora?
A: Para la mayoría de las tiendas, el primer paso son datos de producto correctos. Adoptar un protocolo depende del país, del programa y de lo que ya ofrezca tu plataforma.

Q: ¿Perderé la relación con el cliente?
A: Depende del programa. En el pago con UCP, Google afirma que el minorista sigue siendo el vendedor oficial. Aun así, conviene verificar qué datos del cliente te llegan en cada integración.
:::

Si quieres revisar tu catálogo y tu medición antes de invertir en integraciones, [habla conmigo](#contato).

## Fuentes

- [Adobe: herramientas para marcas ante los agentes personales de IA](https://news.adobe.com/news/2026/12/adobe-unveils-new-tools)
- [Google: comercio agéntico y Universal Commerce Protocol](https://blog.google/products/ads-commerce/agentic-commerce-ai-tools-protocol-retailers-platforms/)
- [Google: novedades de compras en Google Marketing Live](https://blog.google/products-and-platforms/products/shopping/shopping-updates-google-marketing-live/)
- [Ayuda de Merchant Center: UCP y pago en Google](https://support.google.com/merchants/answer/16837055?hl=en)
- [Ayuda de Merchant Center: atributos conversacionales](https://support.google.com/merchants/answer/17085370?hl=en)
- [OpenAI: descubrimiento de productos en ChatGPT](https://openai.com/index/powering-product-discovery-in-chatgpt/)
- [OpenAI Developers: envío de feeds de productos](https://developers.openai.com/commerce/guides/get-started)
