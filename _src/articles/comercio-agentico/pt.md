---
title: Comércio agêntico: como preparar a loja para agentes de IA
description: Comércio agêntico: entenda como agentes de IA pesquisam e compram, o que Google, OpenAI e Adobe anunciaram e como preparar catálogo, site e medição.
slug: comercio-agentico-como-preparar-a-loja
date: 2026-12-21
updated: 2026-12-21
category: ia
summary: Comércio agêntico é a compra em que um agente de IA ajuda a pesquisar, comparar e, em alguns casos, fechar o pedido pela pessoa. Para se preparar, comece por dados de produto corretos, um site que agentes consigam percorrer e uma medição separada desse tráfego. O checkout dentro dos assistentes ainda depende de país e de programa.
---

**Comércio agêntico é o modelo de compra em que um agente de IA ajuda o consumidor a pesquisar, comparar e, em alguns casos, concluir o pedido em nome dele.** A loja continua existindo, mas parte das visitas e das decisões passa a ser mediada por um software.

O assunto ganhou força nesta temporada de fim de ano. Em 16 de dezembro de 2026, a Adobe anunciou ferramentas para marcas atenderem e venderem a agentes pessoais de IA. Google e OpenAI já vinham publicando seus próprios caminhos ao longo do ano. Este guia separa o que dá para fazer agora do que ainda não está disponível para todo mundo.

## O que muda em relação ao e-commerce tradicional?

| | E-commerce tradicional | Comércio agêntico |
|---|---|---|
| Quem navega | A pessoa | A pessoa e um agente de IA |
| Descoberta | Busca, anúncios, redes sociais | Também conversa com assistentes |
| O que pesa na escolha | Página, marca, preço, prova social | Também dados estruturados e completos que o agente consiga ler |
| Onde fecha a compra | No seu site ou app | No seu site ou, em programas específicos, dentro do assistente |

A tabela é um resumo para planejamento. Na prática, os dois modelos vão conviver.

## O que Google, OpenAI e Adobe anunciaram?

**Google.** Em janeiro de 2026, apresentou o Universal Commerce Protocol (UCP), um padrão aberto que cobre da descoberta ao pós-venda. O protocolo permite um botão de compra em listagens elegíveis no Modo IA da Busca e no Gemini, com pagamento por Google Pay, e o varejista continua sendo o vendedor oficial. Segundo a ajuda do Merchant Center, o recurso está restrito a lojistas selecionados, com entrada gradual, e o artigo se aplica a Estados Unidos, Canadá e Austrália. Em maio, o Google informou que o Reino Unido viria depois. Nas páginas do Google consultadas para este texto, o Brasil não aparece entre os mercados do checkout. Confirme a situação atual antes de planejar.

**OpenAI.** Em março de 2026, a empresa informou que a primeira versão do Instant Checkout, a compra dentro do ChatGPT, não oferecia flexibilidade suficiente. Os lojistas passaram a poder usar o próprio checkout, e o foco foi para a descoberta de produtos. O Agentic Commerce Protocol (ACP) é usado para que lojistas enviem catálogos e promoções que aparecem no ChatGPT.

**Adobe.** O anúncio de dezembro inclui recursos para medir o tráfego de agentes, encontrar pontos de atrito no site e um Commerce Business Agent para identificar agentes e oferecer experiências sob medida. A empresa não informou preço nem datas de disponibilidade no comunicado. É um fornecedor falando dos próprios produtos.

No mesmo texto, a Adobe traz dados da semana de ofertas nos Estados Unidos: na Cyber Monday, o tráfego vindo de ferramentas com modelos de linguagem cresceu 91% em um ano e converteu 72% mais que os canais sem IA. A empresa também relata que uma em cada dez páginas de varejo visitadas por um agente apresentou erro. São números do varejo americano, medidos pela própria Adobe, e não devem ser transportados para o Brasil.

## Como preparar a loja para agentes de IA?

1. **Arrume os dados de produto.** Nome, descrição, preço, disponibilidade, variações e identificadores precisam estar corretos e iguais no site e nos feeds.
2. **Mantenha o identificador estável.** A documentação da OpenAI pede que o `item_id` de cada produto não mude entre atualizações.
3. **Responda perguntas reais no catálogo.** O Google criou atributos conversacionais no Merchant Center, como perguntas e respostas, documentos do produto e itens relacionados. Segundo a ajuda oficial, são opcionais e não afetam a aprovação dos produtos que já existem.
4. **Trate o feed como vitrine, não como caixa.** O feed informa o catálogo, mas não atualiza carrinho nem confirma compra. O site precisa validar a oferta atual quando o cliente agir.
5. **Teste a jornada como um agente testaria.** Peça a um assistente para encontrar um produto seu, comparar opções e informar prazo e troca. Anote onde ele erra ou trava.
6. **Deixe políticas claras em texto.** Frete, prazo, troca e garantia escondidos em imagem ou em janelas sobrepostas são mais difíceis de ler para qualquer sistema, e para pessoas também.
7. **Defina regras comerciais antes de integrar.** Decida quais produtos, preços e promoções um agente pode ver e quais só valem no seu canal.

Quem vende por uma plataforma de e-commerce deve perguntar ao fornecedor o que já é entregue pronto. A OpenAI afirma, por exemplo, que os dados de produto de lojistas Shopify já chegam ao ChatGPT pelo Shopify Catalog, sem trabalho extra.

## O que dá para fazer no Brasil agora?

O trabalho que não depende de país é o de base: catálogo limpo, site sem erros, políticas legíveis e medição. Ele melhora a loja para pessoas, para buscadores e para assistentes. Já o checkout dentro do assistente deve ser tratado como item de acompanhamento, com alguém responsável por revisar os anúncios oficiais a cada trimestre.

Para ser encontrado e citado nas respostas, vale revisar o básico de [SEO, AEO e GEO](/artigos/seo-aeo-geo-diferenca-por-onde-comecar/).

## Erros comuns

- Começar pela integração de checkout antes de corrigir o catálogo.
- Ter um preço no feed e outro na página.
- Bloquear robôs e agentes sem saber quais trazem venda e quais só consomem recursos.
- Copiar estatística de outro mercado para justificar investimento.
- Deixar o tema só com TI ou só com marketing. Catálogo, preço, atendimento e dados envolvem várias áreas.

## Como saber se está funcionando?

Acompanhe quatro coisas: erros e divergências no feed, visitas vindas de assistentes, conversão dessas visitas em comparação com os outros canais e pedidos de atendimento sobre informação errada dada por uma IA. No Analytics, separe os assistentes em um canal próprio, como explico em [tráfego de IA no GA4](/artigos/trafego-de-ia-no-ga4-como-medir/). Lembre que parte dessas visitas chega sem origem identificada, então o número é um piso.

## Perguntas frequentes

:::faq
Q: Comércio agêntico é o mesmo que ter um chatbot na loja?
A: Não. O chatbot da loja responde dentro do seu canal. No comércio agêntico, um agente escolhido pelo consumidor também pesquisa e compara, muitas vezes fora do seu site. A marca ainda pode ter o próprio agente para conversar com ele.

Q: Já posso vender dentro do ChatGPT ou do Gemini no Brasil?
A: Não encontramos, nas fontes consultadas em 21 de dezembro de 2026, confirmação de checkout dentro desses assistentes para lojas brasileiras. Consulte as páginas oficiais antes de decidir.

Q: Preciso adotar UCP e ACP agora?
A: Para a maioria das lojas, o primeiro passo é ter dados de produto corretos. A adoção de um protocolo depende do país, do programa e do que a sua plataforma de e-commerce já oferece.

Q: Perco o relacionamento com o cliente?
A: Depende do programa. No checkout por UCP, o Google afirma que o varejista continua sendo o vendedor oficial. Ainda assim, vale verificar quais dados do cliente chegam até você em cada integração.
:::

Se você quer revisar o catálogo e a medição antes de investir em integrações, [fale comigo](#contato).

## Fontes

- [Adobe: ferramentas para marcas diante de agentes pessoais de IA](https://news.adobe.com/news/2026/12/adobe-unveils-new-tools)
- [Google: comércio agêntico e Universal Commerce Protocol](https://blog.google/products/ads-commerce/agentic-commerce-ai-tools-protocol-retailers-platforms/)
- [Google: novidades de compras no Google Marketing Live](https://blog.google/products-and-platforms/products/shopping/shopping-updates-google-marketing-live/)
- [Ajuda do Merchant Center: UCP e checkout no Google](https://support.google.com/merchants/answer/16837055?hl=en)
- [Ajuda do Merchant Center: atributos conversacionais](https://support.google.com/merchants/answer/17085370?hl=en)
- [OpenAI: descoberta de produtos no ChatGPT](https://openai.com/index/powering-product-discovery-in-chatgpt/)
- [OpenAI Developers: envio de feeds de produtos](https://developers.openai.com/commerce/guides/get-started)
