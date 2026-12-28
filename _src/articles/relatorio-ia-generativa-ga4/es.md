---
title: Informe Generative AI en GA4: qué muestra y cómo usarlo
description: GA4 tiene un informe con impresiones y clics de AI Overviews y AI Mode por página. Aprende a activarlo, qué muestra y qué deja fuera.
slug: informe-generative-ai-ga4-como-usar
date: 2026-12-28
updated: 2026-12-28
category: analytics
summary: El informe Generative AI de Google Analytics muestra impresiones, clics y CTR de tus páginas en AI Overviews y AI Mode, por página, país y dispositivo, con datos de Search Console vinculado. No trae posición ni consulta y no se cruza con sesiones o conversiones: sirve para priorizar páginas, no para medir resultados de negocio.
---

**El informe Generative AI de Google Analytics muestra cuántas veces aparecieron las páginas de tu sitio en las funciones de IA de la Búsqueda de Google, como AI Overviews y AI Mode, y cuántos clics llegaron desde ahí.** Usa datos de la propiedad de Search Console vinculada a la tuya y aparece en Informes, en la sección Search Console.

Hasta ahora, medir esa exposición era un punto ciego: las visitas se mezclaban con el tráfico normal de Google. El informe cambia una parte, con límites claros. Esta guía explica cómo activarlo, cómo leerlo y qué no concluir a partir de él.

## ¿Qué es el informe Generative AI de GA4?

Según la página de ayuda de Google Analytics, muestra el rendimiento de las páginas del sitio en funciones generativas de la Búsqueda de Google, incluidas AI Overviews y AI Mode, a partir de la propiedad de Search Console vinculada. Las notas de versión de Google Analytics registran el lanzamiento el 10 de diciembre de 2026. Search Engine Land, que lo informó ese mismo día, sospechó de un despliegue gradual, así que puede que no lo veas de inmediato.

Tiene tres métricas:

- **Impresiones:** cuántas veces se mostraron enlaces a tu sitio en una función de IA.
- **Clics:** clics a tu sitio desde esas funciones.
- **CTR:** clics divididos entre impresiones.

Y tres dimensiones: **página**, **país** y **dispositivo** (computadora, móvil o tableta). La página de ayuda dice que las definiciones coinciden con las del informe de rendimiento Generative AI de Search Console.

## ¿Cómo se activa?

1. **Vincula Search Console a la propiedad de GA4**, en un flujo de datos web. Según Search Engine Journal, necesitas el rol de Editor en la propiedad de GA4 y la propiedad de Search Console verificada.
2. **Publica la colección de Search Console** en la Biblioteca si sigue sin publicar. La misma fuente indica que empieza sin publicar. Confírmalo en tu interfaz, porque cambia.
3. **Abre Informes, expande Search Console y selecciona Generative AI.**
4. **Elige el período.** Los datos empiezan el 18 de mayo de 2026; los períodos anteriores solo muestran lo que existe desde esa fecha.

Search Engine Journal también informa que los datos llegan a GA4 unas 48 horas después de que Search Console los recoge. No saques conclusiones de ayer.

## ¿Qué no muestra el informe?

Esta parte evita malas interpretaciones:

| Límite | Qué significa en la práctica |
|---|---|
| Sin posición media | No sabes en qué lugar de la respuesta de IA apareció tu enlace |
| Sin desglose por consulta | Ves la página, pero no la pregunta que generó la impresión |
| Sin cruce con sesiones, usuarios o eventos clave | Dice cuántos clics llegaron, no qué hizo la persona después |
| Solo tráfico orgánico | No incluye anuncios |
| Puede no aparecer en sitios con pocas impresiones de IA | Según Search Engine Journal, el informe de Search Console puede faltar sin volumen suficiente |

La página de ayuda de Google llama a Search Console la "fuente de verdad" para el diagnóstico de SEO orgánico y sugiere usar Analytics para revisar estas páginas junto con la medición entre canales. En la práctica: confirma las cifras en Search Console y usa GA4 para ver el conjunto.

## ¿Cómo se relaciona con el tráfico de IA que ya medimos?

Son cosas distintas y no deben sumarse. El [tráfico de asistentes como ChatGPT y Gemini](/es/articulos/trafico-de-ia-en-ga4-como-medir/) se mide como sesiones, a partir del origen. El informe Generative AI mide exposición y clics dentro de la Búsqueda de Google, a partir de Search Console. Uno es una sesión de GA4; el otro, datos de búsqueda importados.

Otro detalle de Search Engine Journal: el CTR general de Search Console ya incluye clics de AI Overviews y AI Mode. Al comparar el CTR de IA con el general, usa el mismo período y recuerda esa superposición.

## ¿Cómo usar el dato para decidir?

1. **Lista las páginas con más impresiones en IA.** Son las que Google ya considera útiles para armar respuestas.
2. **Compara impresiones con clics.** Mucha exposición y pocos clics sugiere que la respuesta de IA resuelve la duda sin visita. Es una hipótesis, no un diagnóstico.
3. **Mira por dispositivo y país.** Si el móvil concentra la exposición, revisa la experiencia móvil de esas páginas.
4. **Refuerza lo que ya aparece.** Actualiza datos, pon la respuesta directa al inicio y revisa la estructura, como en la guía de [SEO, AEO y GEO](/es/articulos/seo-aeo-geo-diferencia-por-donde-empezar/).
5. **Guarda una línea base.** Registra los números de hoy para comparar tras cualquier cambio.

Para medir resultados de negocio, cruza con otras fuentes: lo que el informe no une, tienes que unirlo tú, mirando el comportamiento de esas mismas páginas en tus otros informes.

## Errores comunes

- **Tratar una impresión de IA como una visita.** Una impresión es una exhibición, no una sesión.
- **Concluir una caída de tráfico solo con este informe.** Cubre desde mayo de 2026 y no explica causas.
- **Esperar datos por consulta.** No existen aquí.
- **Comparar con Search Console sin alinear períodos.** Los rangos distintos crean diferencias falsas.

## ¿Cómo saber si funciona?

Si el informe abre y muestra filas con páginas, países y dispositivos, la vinculación es correcta. Si no aparece, revisa la vinculación, el rol de Editor, la publicación de la colección y si el sitio tiene volumen suficiente. Si aun así falta, considera que el despliegue puede ser gradual.

:::faq
Q: ¿El informe Generative AI de GA4 muestra sesiones y conversiones?
A: No. Según la documentación, las métricas de IA aparecen separadas de las demás métricas de Analytics, sin cruzarse con sesiones, usuarios o eventos clave.

Q: ¿Desde cuándo hay datos?
A: Desde el 18 de mayo de 2026. Los períodos anteriores solo muestran lo que existe desde esa fecha.

Q: ¿Necesito Search Console para ver el informe?
A: Sí. El informe usa la propiedad de Search Console vinculada al flujo de datos web de GA4.

Q: ¿Puedo ver las consultas detrás de las impresiones?
A: No. Según las fuentes leídas, las filas de IA no traen posición media ni desglose por consulta.

Q: ¿Se pueden obtener estos datos por API?
A: Según Search Engine Journal, la API de Search Console incorporó el 9 de diciembre de 2026 un parámetro de alcance llamado generativeAi. Revisa la documentación oficial antes de usarlo.
:::

## Fuentes

- [Ayuda de Analytics: Generative AI report](https://support.google.com/analytics/answer/19061024?hl=en) (fuente oficial)
- [Ayuda de Analytics: What's new in Google Analytics](https://support.google.com/analytics/answer/9164320?hl=en) (fuente oficial)
- [Search Engine Journal: AI Overview & AI Mode Clicks Now Show Up In GA4 & Search Console API](https://www.searchenginejournal.com/google-ai-overview-ai-mode-clicks-ga4-search-console-api/601140/)
- [Search Engine Land: Google Analytics adds Search Generative AI report](https://searchengineland.com/google-analytics-adds-search-generative-ai-report-504164)

Los detalles de permisos, publicación de la colección, retraso de 48 horas y parámetro de la API vienen de Search Engine Journal, no de la página oficial; confírmalos con Google antes de aplicarlos.

¿Quieres estructurar la medición de tu marketing? [Habla conmigo](#contato).
