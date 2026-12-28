---
title: Relatório Generative AI no GA4: o que mostra e como usar
description: O GA4 ganhou um relatório com impressões e cliques de AI Overviews e AI Mode por página. Veja como ativar, o que ele mostra e o que ele não mostra.
slug: relatorio-generative-ai-ga4-como-usar
date: 2026-12-28
updated: 2026-12-28
category: analytics
summary: O relatório Generative AI do Google Analytics mostra impressões, cliques e CTR das suas páginas em AI Overviews e AI Mode, por página, país e dispositivo, com dados do Search Console vinculado. Ele não traz posição nem consulta e não cruza com sessões ou conversões, então serve para priorizar páginas, não para medir resultado de negócio.
---

**O relatório Generative AI do Google Analytics mostra quantas vezes as páginas do seu site apareceram em recursos de IA da busca do Google, como AI Overviews e AI Mode, e quantos cliques vieram dali.** Ele usa dados do Search Console vinculado à sua propriedade e aparece em Relatórios, na seção Search Console.

Até aqui, medir esse tipo de exposição era um ponto cego: as visitas se misturavam ao Google comum. O relatório muda parte disso, mas com limites claros. Este guia mostra como ativar, como ler e o que não concluir a partir dele.

## O que é o relatório Generative AI do GA4?

Segundo a página de ajuda do Google Analytics, ele mostra como as páginas do site se saem em recursos generativos da Pesquisa Google, incluindo AI Overviews e AI Mode, a partir da propriedade do Search Console vinculada. As notas de versão do Google Analytics registram o lançamento em 10 de dezembro de 2026. A Search Engine Land, que noticiou no mesmo dia, suspeitou de liberação gradual, então você pode não ver o relatório de imediato.

Ele traz três métricas:

- **Impressões:** quantas vezes links para o seu site foram exibidos em um recurso de IA.
- **Cliques:** cliques para o seu site vindos desses recursos.
- **CTR:** cliques divididos por impressões.

E três dimensões: **página**, **país** e **dispositivo** (computador, celular ou tablet). A página de ajuda diz que as definições seguem as do relatório de desempenho Generative AI do Search Console.

## Como ativar o relatório?

1. **Vincule o Search Console à propriedade do GA4**, em um fluxo de dados web. Segundo a Search Engine Journal, é preciso ter o papel de Editor na propriedade do GA4 e a propriedade do Search Console verificada.
2. **Publique a coleção do Search Console** na Biblioteca, se ela ainda estiver como rascunho. A mesma fonte descreve que a coleção começa não publicada. Confirme na sua interface, porque ela muda.
3. **Abra Relatórios, expanda Search Console e selecione Generative AI.**
4. **Escolha o período.** Os dados começam em 18 de maio de 2026; períodos anteriores mostram apenas o que existe a partir dessa data.

A Search Engine Journal informa ainda que os dados chegam ao GA4 cerca de 48 horas depois de coletados pelo Search Console. Não tire conclusões do dia de ontem.

## O que o relatório não mostra?

Esta é a parte que evita erro de interpretação:

| Limite | O que significa na prática |
|---|---|
| Sem posição média | Não dá para saber em que posição o link apareceu dentro da resposta de IA |
| Sem detalhamento por consulta | Você vê a página, mas não a pergunta que gerou a exibição |
| Sem cruzamento com sessões, usuários ou eventos-chave | O relatório diz quantos cliques vieram, não o que a pessoa fez depois |
| Só tráfego orgânico | Não inclui anúncios |
| Pode não aparecer em sites com poucas impressões de IA | Segundo a Search Engine Journal, o relatório do Search Console pode não existir sem volume suficiente |

A página de ajuda do Google chama o Search Console de "fonte da verdade" para diagnóstico de SEO orgânico e sugere usar o Analytics para ver o desempenho dessas páginas junto da medição entre canais. Na prática: confirme números no Search Console e use o GA4 para enxergar o conjunto.

## Como esse relatório se relaciona com o tráfego de IA que já medimos?

São coisas diferentes, e não devem ser somadas. O [tráfego de assistentes como ChatGPT e Gemini](/artigos/trafego-de-ia-no-ga4-como-medir/) é medido por sessões, a partir da origem. O relatório Generative AI mede exposição e cliques dentro da busca do Google, a partir do Search Console. Um é sessão no GA4; o outro, dado de busca importado.

Atenção a mais um detalhe da Search Engine Journal: o CTR geral do Search Console já inclui cliques de AI Overviews e AI Mode. Ao comparar o CTR de IA com o geral, use o mesmo período e lembre dessa sobreposição.

## Como usar o dado para decidir?

1. **Liste as páginas com mais impressões em IA.** São as que o Google já considera úteis para compor respostas.
2. **Compare impressões com cliques.** Muita exposição e pouco clique sugere que a resposta de IA resolve a dúvida sem a visita. Isso é uma hipótese, não um diagnóstico.
3. **Olhe por dispositivo e país.** Se o celular concentra a exposição, revise a experiência mobile dessas páginas.
4. **Reforce o que já aparece.** Atualize dados, deixe a resposta direta no início e confira a estrutura, como no guia de [SEO, AEO e GEO](/artigos/seo-aeo-geo-diferenca-por-onde-comecar/).
5. **Guarde uma linha de base.** Registre os números de hoje para comparar depois de qualquer mudança.

Para medir resultado de negócio, cruze com outras fontes: o que o relatório não une, você precisa unir por conta própria, olhando o comportamento dessas mesmas páginas nos seus outros relatórios.

## Erros comuns

- **Tratar impressão de IA como visita.** Impressão é exibição, não sessão.
- **Concluir queda de tráfego só por este relatório.** Ele cobre a partir de maio de 2026 e não explica causa.
- **Esperar dados por consulta.** Não existem nele.
- **Comparar com o Search Console sem alinhar períodos.** As diferenças de período geram divergências falsas.

## Como saber se está funcionando?

Se o relatório abre e mostra linhas com páginas, países e dispositivos, a ligação está correta. Se ele não aparece, confira o vínculo, o papel de Editor, a publicação da coleção e se o site tem volume suficiente. Se mesmo assim faltar, considere que a liberação pode ser gradual.

:::faq
Q: O relatório Generative AI do GA4 mostra sessões e conversões?
A: Não. Segundo a documentação, as métricas de IA aparecem separadas das demais métricas do Analytics, sem cruzar com sessões, usuários ou eventos-chave.

Q: Desde quando há dados?
A: Desde 18 de maio de 2026. Períodos anteriores mostram só o que existe a partir dessa data.

Q: Preciso do Search Console para ver o relatório?
A: Sim. O relatório usa a propriedade do Search Console vinculada ao fluxo de dados web do GA4.

Q: Dá para ver as consultas que levaram à exibição?
A: Não. Segundo as fontes lidas, as linhas de IA não trazem posição média nem detalhamento por consulta.

Q: Existe forma de puxar esses dados por API?
A: Segundo a Search Engine Journal, a API do Search Console ganhou, em 9 de dezembro de 2026, um parâmetro de escopo chamado generativeAi. Confira a documentação oficial antes de usar.
:::

## Fontes

- [Google Analytics Ajuda: Generative AI report](https://support.google.com/analytics/answer/19061024?hl=en) (fonte oficial)
- [Google Analytics Ajuda: What's new in Google Analytics](https://support.google.com/analytics/answer/9164320?hl=en) (fonte oficial)
- [Search Engine Journal: AI Overview & AI Mode Clicks Now Show Up In GA4 & Search Console API](https://www.searchenginejournal.com/google-ai-overview-ai-mode-clicks-ga4-search-console-api/601140/)
- [Search Engine Land: Google Analytics adds Search Generative AI report](https://searchengineland.com/google-analytics-adds-search-generative-ai-report-504164)

Os detalhes de permissão, publicação da coleção, atraso de 48 horas e parâmetro da API vêm da Search Engine Journal, não da página oficial; confirme no Google antes de aplicar.

Quer estruturar a medição do seu marketing? [Fale comigo](#contato).
