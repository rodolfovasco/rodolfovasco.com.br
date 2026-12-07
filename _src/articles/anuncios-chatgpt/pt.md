---
title: Anúncios no ChatGPT: o que muda para quem faz mídia
description: O ChatGPT passou a exibir anúncios no Brasil. Veja como funcionam, quem os vê, como se compra e o que o time de mídia deve testar e medir.
slug: anuncios-no-chatgpt-o-que-muda-para-midia
date: 2026-12-07
updated: 2026-12-07
category: performance
summary: Os anúncios no ChatGPT aparecem dentro da conversa, em formato patrocinado, para adultos logados nos planos Free e Go. Segundo a OpenAI, eles chegaram ao Brasil em agosto de 2026. Para quem faz mídia, vale tratar como canal de teste, com meta de conversão clara e medição própria.
---

**Anúncios no ChatGPT são anúncios patrocinados exibidos dentro da conversa com o assistente, identificados como publicidade e separados da resposta.** Segundo a OpenAI, eles começaram nos Estados Unidos em fevereiro de 2026 e foram lançados no Brasil em 11 de agosto de 2026, para usuários adultos logados nos planos Free e Go.

Para quem cuida de mídia paga, a pergunta prática não é "se" olhar para esse canal, e sim "como" testá-lo sem queimar orçamento. Este texto reúne o que as fontes consultadas confirmam, o que ainda é incerto e um roteiro de teste.

## Como funcionam os anúncios no ChatGPT?

De acordo com a página da OpenAI sobre o teste, o anúncio aparece na própria conversa, ao lado da resposta, em formato de listagem patrocinada. A escolha combina os anúncios enviados pelos anunciantes com o tema da conversa, o histórico de chats e as interações anteriores com anúncios. Quando há vários anunciantes, o mais relevante para a conversa aparece primeiro.

A OpenAI afirma que os anúncios não influenciam as respostas e que ficam visualmente separados do conteúdo orgânico. Essa é uma declaração da própria empresa, e não algo que dê para auditar de fora.

## Quem vê, quem não vê?

| | Vê anúncios? |
|---|---|
| Adultos logados nos planos Free e Go | Sim |
| Plus, Pro, Business, Enterprise e Education | Não |
| Contas de menores de 18 anos (informado ou estimado) | Não |
| Conversas sobre saúde, saúde mental e política | Anúncios mantidos longe desses temas |

A OpenAI também diz que usuários do plano Free podem optar por não ver anúncios, em troca de menos mensagens gratuitas por dia. Na prática, o alcance do canal depende de quantas pessoas usam os planos gratuitos e de baixo custo, e a página oficial não informa números de audiência no Brasil.

Uma fonte secundária (Keywords Everywhere, que vende ferramentas de SEO) relata mudanças de política posteriores sobre temas regulados, como saúde e finanças. Como isso não aparece na página oficial consultada, trate como informação a confirmar antes de planejar campanhas nesses setores.

## O que se sabe sobre a compra de mídia?

Segundo reportagem da Unite.AI, a página de disponibilidade do Ads Manager da OpenAI, atualizada em 6 de agosto de 2026, listava o Brasil como disponível. Note que a OpenAI cita 11 de agosto para o lançamento; a diferença de datas não está explicada nas fontes. A mesma reportagem descreve:

- compra por CPM e por CPC, em leilão de segundo preço ponderado por relevância;
- otimização de campanha para conversões, como vendas e cadastros;
- formato carrossel, com vários produtos do mesmo anunciante;
- integrações de mensuração com Hightouch e Triple Whale;
- "Sponsored Agents" mencionados nos termos de ferramentas de anúncios, mas ainda sem disponibilidade pública.

Em 5 de novembro de 2026, a OpenAI avisou os anunciantes sobre mudanças nos lances, segundo o Search Engine Roundtable. Valem a partir de 9 de novembro:

- Target CPA (custo-alvo por ação) passa a substituir o Max Bid nas novas campanhas de conversão;
- Target CPC substitui o Max CPC nas novas campanhas de cliques;
- Max Bid e Max CPC deixam de existir em 1º de janeiro de 2027, e as campanhas antigas migram;
- "Maximize results" passa a se chamar "intelligent bidding".

A OpenAI recomendou, segundo a mesma fonte, checar os sinais de conversão (Pixel ou Conversions API), acompanhar os alertas de Event Quality Score e definir metas com base no CPA ou CPC real recente, porque metas apertadas demais podem reduzir a entrega.

## O que testar primeiro?

1. **Defina a pergunta do teste.** Exemplo: "esse canal gera cadastros qualificados a um custo aceitável?". Sem pergunta, o teste vira gasto.
2. **Escolha temas em que a conversa é de decisão.** O anúncio nasce do contexto do chat. Produtos e serviços comparáveis tendem a fazer mais sentido do que marca pura.
3. **Instale e valide a medição antes de gastar.** Pixel ou Conversions API configurados, evento de conversão conferido, UTMs padronizadas.
4. **Comece com orçamento pequeno e meta realista.** Use como referência o CPA recente de outros canais, não um número otimista.
5. **Separe a leitura.** Não misture o resultado com Search ou Social: crie um canal próprio nos relatórios.
6. **Revise criativos com o time de marca.** O texto aparece em contexto conversacional; precisa ser claro, verificável e sem promessa que a página de destino não cumpre.

## Como medir o resultado?

O que a OpenAI informa é que o anunciante recebe apenas dados agregados de desempenho, como visualizações e cliques, e não acessa conversas nem dados pessoais. Isso limita a análise de público. Por isso:

- compare conversões atribuídas pelo Ads Manager com as do seu analytics;
- use parâmetros de campanha para identificar a origem no GA4 (veja [Tráfego de IA no GA4: como medir ChatGPT e Gemini](/artigos/trafego-de-ia-no-ga4-como-medir/));
- acompanhe a qualidade pós-clique (taxa de conversão do lead em venda), não só o CPA do cadastro;
- registre a data de cada mudança de lance, já que a migração de janeiro pode alterar a entrega.

## Erros comuns

- Tratar como Google Search: o anúncio aparece em conversa, não em lista de resultados.
- Subir campanha sem conversão configurada e otimizar para clique.
- Fixar uma meta de CPA agressiva logo no início.
- Comparar o canal com outros sem considerar que ele é novo, com menos histórico de benchmarks.
- Assumir regras de segmentação ou políticas sem conferir a documentação atual.

## O que muda na estratégia de mídia?

O canal reforça um ponto do artigo [Mídia de performance na era da IA](/artigos/midia-de-performance-na-era-da-ia/): quando a plataforma decide mais, o diferencial do time passa a ser dado de qualidade, criativo e medição. Os anúncios no ChatGPT também lembram que a descoberta está migrando para assistentes, algo que afeta tanto a mídia paga quanto o trabalho orgânico.

:::faq
Q: Os anúncios do ChatGPT já funcionam no Brasil?
A: Segundo a OpenAI, os anúncios foram lançados no Brasil em 11 de agosto de 2026, para adultos logados nos planos Free e Go. Confirme a disponibilidade da sua conta no Ads Manager.
Q: Quem não vê anúncios no ChatGPT?
A: Contas dos planos Plus, Pro, Business, Enterprise e Education, contas de menores de 18 anos e conversas sobre temas como saúde, saúde mental e política, conforme a OpenAI.
Q: O anunciante tem acesso às conversas dos usuários?
A: Não, segundo a OpenAI. O anunciante recebe apenas dados agregados de desempenho, como visualizações e cliques.
Q: Como o ChatGPT cobra pelos anúncios?
A: Conforme a Unite.AI, a compra é por CPM e por CPC. Segundo o Search Engine Roundtable, a partir de 9 de novembro de 2026 as novas campanhas usam Target CPA ou Target CPC, e Max Bid e Max CPC acabam em 1º de janeiro de 2027.
:::

## Fontes

- [Testing ads in ChatGPT, OpenAI](https://openai.com/index/testing-ads-in-chatgpt/) (fonte primária)
- [ChatGPT Ads Arrive in Brazil as OpenAI Adds Conversion Tools and Carousels, Unite.AI](https://www.unite.ai/chatgpt-ads-arrive-in-brazil-as-openai-adds-conversion-tools-and-carousels/) (fonte secundária; relata a página de disponibilidade do Ads Manager)
- [OpenAI Updates ChatGPT Ads Bidding Options, Search Engine Roundtable](https://www.seroundtable.com/openai-updates-chatgpt-ads-bidding-options-42470.html) (fonte secundária; relata e-mail da OpenAI aos anunciantes)
- [ChatGPT Ads: Launch Dates, Markets, Ads Manager and Policy, Keywords Everywhere](https://keywordseverywhere.com/news/chatgpt-updates/chatgpt-ads/) (fonte secundária; o site vende ferramentas de SEO)

Os detalhes de lances e do Ads Manager vêm de fontes secundárias e devem ser confirmados no Ads Manager e na documentação oficial da OpenAI antes de planejar verba.

Quer testar esse canal com método e medição desde o primeiro dia? [Fale comigo](#contato).
