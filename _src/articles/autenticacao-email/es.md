---
title: SPF, DKIM y DMARC: qué exigen Gmail, Yahoo y Outlook
description: ¿Envías email marketing en volumen? Mira qué hacen SPF, DKIM y DMARC, qué exigen Yahoo y Outlook a los remitentes masivos y un checklist para tu dominio.
slug: spf-dkim-dmarc-requisitos-gmail-yahoo-outlook
date: 2026-11-30
updated: 2026-11-30
category: martech
summary: SPF, DKIM y DMARC son los tres registros DNS que prueban que un email salió de verdad de tu dominio. Gmail, Yahoo y Outlook esperan esta autenticación de quien envía en volumen. El punto de partida es SPF y DKIM en regla, DMARC al menos en p=none y una baja sencilla.
---

**SPF, DKIM y DMARC son tres registros DNS que prueban que un email salió realmente de tu dominio y no fue alterado en el camino.** Los grandes proveedores de correo ya los esperan de quien envía en volumen, y una campaña sin ellos corre el riesgo de ir a spam o de ser rechazada.

Si trabajas con email marketing, CRM o automatización, esto ya no es solo tarea de TI. La autenticación decide si tu base recibe el mensaje. Esta guía explica cada registro, resume lo que publican Yahoo y Outlook y trae un checklist para revisar tu dominio.

## ¿Qué son SPF, DKIM y DMARC?

Según la guía de Yahoo para remitentes, funcionan así:

- **SPF** permite que el dominio liste qué direcciones IP están autorizadas a enviar email en su nombre.
- **DKIM** firma el mensaje y permite verificar que el contenido no cambió en tránsito.
- **DMARC** indica que el mensaje está protegido por DKIM, por SPF o por ambos, y le dice al proveedor receptor qué hacer si ninguno pasa.

En la práctica: SPF dice quién puede enviar, DKIM prueba que el mensaje está íntegro y DMARC define la política y da visibilidad. Un error común es creer que con uno basta.

## ¿Quién es un remitente masivo?

El criterio varía según el proveedor y no todos publican la cifra.

| Proveedor | Qué dicen las fuentes |
|---|---|
| Outlook.com (Hotmail, Live, Outlook) | Microsoft habla de dominios que envían más de 5.000 emails al día a cuentas de consumo de Outlook.com. En vigor desde el 5 de mayo de 2025. |
| Yahoo | La guía de Yahoo no cita un volumen. Proveedores de herramientas afirman que Yahoo no publica un límite numérico. |
| Gmail | Fuentes secundarias mencionan unos 5.000 mensajes o más al día a cuentas Gmail, sumando todos los flujos del dominio. No pude leer la página oficial de Google en esta investigación. |

Dos precauciones. Primero, el volumen cuenta todo el dominio: marketing, transaccional y correo interno suman, según las fuentes de mercado. Segundo, aunque estés por debajo del umbral, autenticar es buena práctica, y Yahoo aplica parte de sus reglas a todos los remitentes.

## ¿Qué exige cada proveedor?

**Outlook.com (Microsoft).** En su anuncio oficial, Microsoft lista SPF y DKIM como obligatorios (deben pasar) y DMARC al menos con p=none, alineado con SPF o DKIM, preferiblemente con ambos. Los mensajes que no cumplen se rechazan con el error 550 5.7.515, que indica que el dominio de envío no cumple el nivel de autenticación exigido. El texto de Microsoft aún menciona el envío a la carpeta de correo no deseado en un pasaje, así que confirma el comportamiento en tu propio monitoreo. El enlace de baja funcional aparece como recomendación, no como obligación.

**Yahoo.** La guía de Yahoo pide, entre otros puntos:

- autenticación con SPF y DKIM, y DMARC al menos con p=none, pasando;
- el dominio del From alineado con el dominio de SPF o de DKIM;
- DNS directo e inverso válidos para las IP de envío;
- cabecera de baja (list-unsubscribe) funcional, con soporte de un clic, más un enlace visible en el cuerpo, y solicitudes atendidas en un máximo de 2 días;
- tasa de spam por debajo de 0,3%.

**Gmail.** Fuentes de mercado resumen requisitos parecidos: SPF, DKIM, DMARC, baja de un clic en mensajes de marketing y tasa de spam baja, con 0,3% como techo y meta por debajo de 0,1%. Como no leí la página oficial de Google, toma estas cifras como referencia y confírmalas en la documentación de Google para remitentes.

## ¿Qué es la alineación y por qué rompe campañas?

Alineación significa que el dominio del From coincide (o es de la misma familia) con el dominio que pasó SPF o DKIM. Yahoo pide alineación con uno de los dos, y Microsoft prefiere ambos.

El fallo típico ocurre cuando una plataforma de email envía en nombre de tu marca usando su propio dominio. El SPF pasa, pero para el dominio de la plataforma, y el DMARC falla. La solución suele ser configurar en la plataforma un dominio de envío propio, con DKIM firmando como tu dominio.

## ¿Cómo configurarlo paso a paso?

1. **Lista todo lo que envía email con tu dominio:** plataforma de email marketing, CRM, sistema de ventas, soporte, notificaciones del sitio.
2. **Configura SPF** con los remitentes autorizados en un único registro SPF por dominio.
3. **Activa DKIM en cada herramienta** usando tu dominio y publica las claves en el DNS.
4. **Publica DMARC en p=none** con una dirección para recibir informes. Es el mínimo que piden Yahoo y Microsoft.
5. **Lee los informes durante unas semanas** y corrige los remitentes que fallan.
6. **Solo entonces endurece la política** a cuarentena y luego rechazo, cuando todos los flujos legítimos pasen. Una fuente de mercado recuerda que p=none solo monitorea y no protege contra la suplantación de tu dominio.
7. **Configura la baja de un clic** y procésala en un máximo de 2 días.

## Errores comunes

- **Tener DMARC sin mirar los informes.** p=none sin revisión es solo un registro en el DNS.
- **Olvidar un sistema que envía email.** La herramienta olvidada se vuelve el remitente que falla.
- **Más de un registro SPF en el mismo dominio.** Debe haber uno, con todos los remitentes.
- **Pasar a rechazo demasiado pronto.** Puedes bloquear email legítimo.
- **Ignorar la tasa de spam.** La autenticación ayuda, pero las quejas de los usuarios siguen pesando.

## ¿Cómo saber si está funcionando?

Envía un mensaje de prueba a cuentas de los principales proveedores y revisa en las cabeceras que SPF, DKIM y DMARC aparezcan como aprobados. Después sigue los informes de DMARC y los paneles de reputación de los proveedores. La pregunta de negocio es la de siempre: ¿la campaña llega a la bandeja de entrada y genera respuesta? Si ya mides resultados de marketing, mira también [Tráfico de IA en GA4: cómo medir ChatGPT y Gemini](/es/articulos/trafico-de-ia-en-ga4-como-medir/) para una visión más completa de lo que llega al sitio.

## Preguntas rápidas

:::faq
Q: ¿Necesito DMARC si envío pocos emails?
A: Las reglas de volumen apuntan a remitentes masivos, pero Yahoo aplica parte de sus reglas a todos, y autenticar es buena práctica con cualquier volumen.

Q: ¿Basta con p=none?
A: Para cumplir el mínimo citado por Yahoo y Microsoft, sí. Pero p=none solo monitorea y no impide que otros suplanten tu dominio. Endurece la política tras revisar los informes.

Q: Si SPF y DKIM pasan, ¿pasa el DMARC?
A: No necesariamente. DMARC exige que el dominio del From esté alineado con el de SPF o DKIM.

Q: ¿La baja de un clic es obligatoria?
A: Yahoo exige la cabecera con soporte de un clic en mensajes de marketing. Microsoft trata la baja funcional como recomendación. En ambos casos, es lo que el usuario espera.

Q: ¿Por qué rechazaron mi email en Outlook?
A: El error 550 5.7.515 indica que el dominio de envío no cumple el nivel de autenticación exigido. Revisa SPF, DKIM y DMARC.
:::

## Fuentes

- [Yahoo: Sender best practices](https://senders.yahooinc.com/best-practices/) (fuente primaria)
- [Microsoft: Outlook's new requirements for high-volume senders](https://techcommunity.microsoft.com/blog/microsoftdefenderforoffice365blog/strengthening-email-ecosystem-outlooks-new-requirements-for-high%E2%80%90volume-senders/4399730) (fuente primaria)
- [dmarc.com: Gmail and Yahoo's sender requirements, explained](https://dmarc.com/en/blog/gmail-yahoo-sender-requirements) (la empresa vende una herramienta de DMARC)
- [DMARCguard: Google, Yahoo & Microsoft DMARC Requirements](https://dmarcguard.io/blog/google-yahoo-dmarc-requirements/) (la empresa vende una herramienta de DMARC)
- [MarkRelay: Bulk Sender Requirements](https://markrelay.com/research/bulk-sender-requirements-gmail-yahoo-outlook) (la empresa vende un producto de email)

La información sobre Gmail viene de fuentes secundarias. Confírmala en la documentación oficial de Google antes de decidir.

¿Quieres ordenar el email y la martech de tu operación? [Habla conmigo](#contato).
