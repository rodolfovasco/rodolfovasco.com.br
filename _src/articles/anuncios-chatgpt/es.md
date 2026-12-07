---
title: Anuncios en ChatGPT: qué cambia para medios pagados
description: ChatGPT ya muestra anuncios, también en Brasil y México. Mira cómo funcionan, quién los ve, cómo se compra y qué debe probar un equipo de medios.
slug: anuncios-en-chatgpt-que-cambia-para-medios
date: 2026-12-07
updated: 2026-12-07
category: performance
summary: Los anuncios en ChatGPT aparecen dentro de la conversación como listados patrocinados para adultos con sesión iniciada en los planes Free y Go. Según OpenAI, llegaron a Brasil, México, Reino Unido, Japón y Corea del Sur en agosto de 2026. Conviene tratarlo como canal de prueba, con meta de conversión clara y medición propia.
---

**Los anuncios en ChatGPT son anuncios patrocinados que se muestran dentro de la conversación con el asistente, identificados como publicidad y separados de la respuesta.** Según OpenAI, comenzaron en Estados Unidos en febrero de 2026 y se lanzaron el 11 de agosto de 2026 en Reino Unido, México, Brasil, Japón y Corea del Sur, para adultos con sesión iniciada en los planes Free y Go.

Para quien gestiona medios pagados, la pregunta práctica no es si mirar este canal, sino cómo probarlo sin quemar presupuesto. Este texto reúne lo que confirman las fuentes consultadas, lo que sigue siendo incierto y una hoja de ruta de prueba.

## ¿Cómo funcionan los anuncios en ChatGPT?

Según la página de OpenAI sobre la prueba, el anuncio aparece en la propia conversación, junto a la respuesta, como listado patrocinado. La selección cruza los anuncios enviados por los anunciantes con el tema de la conversación, el historial de chats y las interacciones previas con anuncios. Si hay varios anunciantes, se muestra primero el más relevante para la conversación.

OpenAI afirma que los anuncios no influyen en las respuestas y que se mantienen visualmente separados del contenido orgánico. Es una declaración de la propia empresa y no se puede auditar desde fuera.

## ¿Quién ve anuncios y quién no?

| | ¿Ve anuncios? |
|---|---|
| Adultos con sesión iniciada en Free y Go | Sí |
| Plus, Pro, Business, Enterprise y Education | No |
| Cuentas de menores de 18 años (informado o estimado) | No |
| Conversaciones sobre salud, salud mental y política | Anuncios alejados de estos temas |

OpenAI también dice que los usuarios del plan Free pueden optar por no ver anuncios a cambio de menos mensajes gratuitos al día. En la práctica, el alcance del canal depende de cuánta gente use los planes gratuitos y de bajo costo, y la página oficial no informa cifras de audiencia por país.

Una fuente secundaria (Keywords Everywhere, que vende herramientas de SEO) relata cambios de política posteriores sobre temas regulados, como salud y finanzas. Como no aparece en la página oficial consultada, trátalo como información por confirmar antes de planificar campañas en esos sectores.

## ¿Qué se sabe de la compra de medios?

Según Unite.AI, la página de disponibilidad del Ads Manager de OpenAI, actualizada el 6 de agosto de 2026, listaba a Brasil como disponible y marcaba México como "coming soon". OpenAI cita el 11 de agosto para el lanzamiento; las fuentes no explican la diferencia de fechas. El mismo reportaje describe:

- compra por CPM y por CPC, en subasta de segundo precio ponderada por relevancia;
- optimización de campañas para conversiones, como ventas y registros;
- formato carrusel, con varios productos del mismo anunciante;
- integraciones de medición con Hightouch y Triple Whale;
- "Sponsored Agents" mencionados en los términos de herramientas de anuncios, aún sin disponibilidad pública.

El 5 de noviembre de 2026, OpenAI avisó a los anunciantes de cambios en las pujas, según Search Engine Roundtable. Rigen desde el 9 de noviembre:

- Target CPA reemplaza a Max Bid en las nuevas campañas de conversión;
- Target CPC reemplaza a Max CPC en las nuevas campañas de clics;
- Max Bid y Max CPC se descontinúan el 1 de enero de 2027 y las campañas antiguas migran;
- "Maximize results" pasa a llamarse "intelligent bidding".

Según la misma fuente, OpenAI recomendó revisar las señales de conversión (Pixel o Conversions API), seguir las alertas de Event Quality Score y fijar metas a partir del CPA o CPC real reciente, porque metas demasiado estrictas pueden reducir la entrega.

## ¿Qué probar primero?

1. **Define la pregunta de la prueba.** Por ejemplo: "¿este canal genera leads calificados a un costo aceptable?". Sin pregunta, la prueba es solo gasto.
2. **Elige temas donde la conversación sea de decisión.** El anuncio nace del contexto del chat. Productos y servicios comparables suelen encajar mejor que la marca pura.
3. **Instala y valida la medición antes de gastar.** Pixel o Conversions API configurados, evento de conversión verificado, UTM estandarizadas.
4. **Empieza con presupuesto pequeño y meta realista.** Usa como referencia el CPA reciente de otros canales, no un número optimista.
5. **Reporta por separado.** No mezcles el resultado con Search o Social; dale su propio canal en los informes.
6. **Revisa los creativos con el equipo de marca.** El texto aparece en un contexto conversacional; debe ser claro, verificable y sin promesas que la página de destino no cumpla.

## ¿Cómo medir el resultado?

OpenAI informa que el anunciante recibe solo datos agregados de rendimiento, como visualizaciones y clics, y no accede a conversaciones ni datos personales. Eso limita el análisis de audiencia. Por eso:

- compara las conversiones atribuidas en Ads Manager con las de tu analítica;
- usa parámetros de campaña para identificar el origen en GA4 (mira [Tráfico de IA en GA4: cómo medir ChatGPT y Gemini](/es/articulos/trafico-de-ia-en-ga4-como-medir/));
- sigue la calidad posterior al clic (tasa de lead a venta), no solo el CPA del registro;
- anota la fecha de cada cambio de puja, ya que la migración de enero puede alterar la entrega.

## Errores comunes

- Tratarlo como Google Search: el anuncio aparece en una conversación, no en una lista de resultados.
- Lanzar sin conversión configurada y optimizar por clics.
- Fijar una meta de CPA agresiva desde el inicio.
- Compararlo con otros canales sin considerar que es nuevo y con pocos benchmarks.
- Asumir reglas de segmentación o políticas sin revisar la documentación vigente.

## ¿Qué cambia en la estrategia de medios?

El canal refuerza una idea del artículo [Medios de performance en la era de la IA](/es/articulos/medios-de-performance-en-la-era-de-la-ia/): cuando la plataforma decide más, la ventaja del equipo pasa a ser la calidad de los datos, el creativo y la medición. Los anuncios en ChatGPT también muestran que el descubrimiento migra hacia los asistentes, algo que afecta tanto a los medios pagados como al trabajo orgánico.

:::faq
Q: ¿Los anuncios de ChatGPT ya funcionan en Brasil y México?
A: Según OpenAI, los anuncios se lanzaron el 11 de agosto de 2026 en Brasil, México, Reino Unido, Japón y Corea del Sur, para adultos con sesión iniciada en Free y Go. Confirma la disponibilidad de tu cuenta en Ads Manager.
Q: ¿Quién no ve anuncios en ChatGPT?
A: Según OpenAI: cuentas Plus, Pro, Business, Enterprise y Education, cuentas de menores de 18 años y conversaciones sobre temas como salud, salud mental y política.
Q: ¿El anunciante accede a las conversaciones de los usuarios?
A: No, según OpenAI. El anunciante recibe solo datos agregados de rendimiento, como visualizaciones y clics.
Q: ¿Cómo se cobran los anuncios de ChatGPT?
A: Según Unite.AI, la compra es por CPM y por CPC. Según Search Engine Roundtable, desde el 9 de noviembre de 2026 las nuevas campañas usan Target CPA o Target CPC, y Max Bid y Max CPC terminan el 1 de enero de 2027.
:::

## Fuentes

- [Testing ads in ChatGPT, OpenAI](https://openai.com/index/testing-ads-in-chatgpt/) (fuente primaria)
- [ChatGPT Ads Arrive in Brazil as OpenAI Adds Conversion Tools and Carousels, Unite.AI](https://www.unite.ai/chatgpt-ads-arrive-in-brazil-as-openai-adds-conversion-tools-and-carousels/) (secundaria; informa sobre la página de disponibilidad del Ads Manager)
- [OpenAI Updates ChatGPT Ads Bidding Options, Search Engine Roundtable](https://www.seroundtable.com/openai-updates-chatgpt-ads-bidding-options-42470.html) (secundaria; informa un correo de OpenAI a los anunciantes)
- [ChatGPT Ads: Launch Dates, Markets, Ads Manager and Policy, Keywords Everywhere](https://keywordseverywhere.com/news/chatgpt-updates/chatgpt-ads/) (secundaria; el sitio vende herramientas de SEO)

Los detalles de pujas y del Ads Manager vienen de fuentes secundarias y deben confirmarse en Ads Manager y en la documentación oficial de OpenAI antes de planificar presupuesto.

¿Quieres probar este canal con método y medición desde el primer día? [Habla conmigo](#contato).
