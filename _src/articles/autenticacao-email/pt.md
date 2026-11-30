---
title: SPF, DKIM e DMARC: o que exigem Gmail, Yahoo e Outlook
description: Enviou e-mail marketing em volume? Veja o que SPF, DKIM e DMARC fazem, o que Yahoo e Outlook exigem de remetentes em massa e um checklist para o seu domínio.
slug: spf-dkim-dmarc-exigencias-gmail-yahoo-outlook
date: 2026-11-30
updated: 2026-11-30
category: martech
summary: SPF, DKIM e DMARC são os três registros que provam que um e-mail veio mesmo do seu domínio. Gmail, Yahoo e Outlook exigem essa autenticação de quem envia em volume, e o ponto de partida é ter SPF e DKIM passando, DMARC ao menos em p=none e um descadastro simples.
---

**SPF, DKIM e DMARC são três registros de DNS que comprovam que um e-mail realmente saiu do seu domínio e não foi alterado no caminho.** Os grandes provedores passaram a exigir esses registros de quem envia e-mail em volume, e uma campanha sem eles corre o risco de ir para o spam ou de ser rejeitada.

Para quem trabalha com e-mail marketing, CRM ou automação, isso deixou de ser tarefa só do time de TI. A autenticação decide se a sua base recebe a mensagem. Este guia explica cada registro, resume o que Yahoo e Outlook publicam e traz um checklist para conferir o seu domínio.

## O que são SPF, DKIM e DMARC?

Segundo o Yahoo, em seu guia para remetentes, os três funcionam assim:

- **SPF** permite que o domínio liste quais endereços IP estão autorizados a enviar e-mail em nome dele.
- **DKIM** assina a mensagem e permite verificar que o conteúdo não foi alterado em trânsito.
- **DMARC** informa que a mensagem está protegida por DKIM, por SPF ou por ambos, e diz ao provedor receptor o que fazer se nenhum dos dois passar.

Na prática: SPF diz quem pode enviar, DKIM prova que a mensagem é íntegra e DMARC define a regra e dá visibilidade. Um erro comum é achar que um deles basta.

## Quem é considerado remetente em massa?

O critério varia por provedor e nem todos publicam o número.

| Provedor | O que as fontes dizem |
|---|---|
| Outlook.com (Hotmail, Live, Outlook) | A Microsoft fala em domínios que enviam mais de 5.000 e-mails por dia para contas de consumo da Outlook.com. Valeu a partir de 5 de maio de 2025. |
| Yahoo | O guia do Yahoo não cita um volume. Fornecedores de ferramentas afirmam que o Yahoo não publica um limite numérico. |
| Gmail | Fontes secundárias falam em cerca de 5.000 mensagens ou mais por dia para contas Gmail, somando todos os fluxos do domínio. Não consegui ler a página oficial do Google nesta pesquisa. |

Dois cuidados. Primeiro, o volume conta o domínio inteiro: marketing, transacional e mensagens internas entram na soma, segundo as fontes de mercado. Segundo, mesmo abaixo do limite, autenticar é boa prática, e o Yahoo aplica parte das regras a todos os remetentes.

## O que cada provedor exige?

**Outlook.com (Microsoft).** No anúncio oficial, a Microsoft lista SPF e DKIM como obrigatórios (devem passar) e DMARC com ao menos p=none, alinhado com SPF ou DKIM, de preferência com os dois. Mensagens fora do padrão passam a ser rejeitadas com o erro 550 5.7.515, que informa que o domínio não atende ao nível de autenticação exigido. O texto da própria Microsoft ainda menciona o envio para a pasta de lixo eletrônico em um trecho, então confirme o comportamento no seu monitoramento. O link de descadastro funcional aparece como recomendação, não como obrigação.

**Yahoo.** O guia do Yahoo pede, entre outros pontos:

- autenticação com SPF e DKIM, e DMARC com ao menos p=none, passando;
- o domínio do campo From alinhado ao domínio do SPF ou do DKIM;
- DNS direto e reverso válidos para os IPs de envio;
- cabeçalho de descadastro (list-unsubscribe) funcional, com suporte a um clique, mais um link visível no corpo, e pedidos atendidos em até 2 dias;
- taxa de spam abaixo de 0,3%.

**Gmail.** Fontes de mercado resumem requisitos parecidos: SPF, DKIM, DMARC, descadastro de um clique em mensagens de marketing e taxa de spam baixa, com 0,3% como teto e meta abaixo de 0,1%. Como não li a página oficial do Google, trate esses números como referência e confirme na documentação do Google para remetentes.

## O que é alinhamento e por que ele derruba campanhas?

Alinhamento significa que o domínio que aparece no From é o mesmo (ou da mesma família) do domínio que passou no SPF ou no DKIM. O Yahoo pede alinhamento com um dos dois, e a Microsoft prefere os dois.

O erro típico acontece quando uma plataforma de e-mail envia em nome da sua marca usando o domínio dela. O SPF passa, mas para o domínio da plataforma, e o DMARC falha. A solução costuma ser configurar na plataforma um domínio de envio próprio, com DKIM assinando como o seu domínio.

## Como configurar passo a passo?

1. **Liste tudo o que envia e-mail com o seu domínio:** plataforma de e-mail marketing, CRM, sistema de vendas, suporte, notificações do site.
2. **Configure SPF** incluindo os remetentes autorizados em um único registro SPF por domínio.
3. **Ative o DKIM em cada ferramenta** usando o seu domínio e publique as chaves no DNS.
4. **Publique o DMARC em p=none** com um endereço para receber relatórios. Esse é o mínimo pedido pelo Yahoo e pela Microsoft.
5. **Leia os relatórios por algumas semanas** e corrija os remetentes que falham.
6. **Só então avance a política** para quarentena e depois rejeição, quando todos os fluxos legítimos estiverem passando. Uma fonte de mercado lembra que p=none apenas monitora e não protege contra falsificação do seu domínio.
7. **Configure o descadastro de um clique** e o processe em até 2 dias.

## Erros comuns

- **Ter DMARC sem ter olhado os relatórios.** p=none sem leitura é só um registro no DNS.
- **Esquecer um sistema que envia e-mail.** Uma ferramenta esquecida vira o remetente que falha.
- **Mais de um registro SPF no mesmo domínio.** O correto é um só, com todos os remetentes.
- **Mudar para rejeição cedo demais.** Você pode bloquear e-mails legítimos.
- **Ignorar a taxa de spam.** A autenticação ajuda, mas reclamações dos usuários continuam pesando.

## Como saber se está funcionando?

Envie uma mensagem de teste para contas dos provedores e confira nos cabeçalhos se SPF, DKIM e DMARC aparecem como aprovados. Depois acompanhe os relatórios do DMARC e o painel de reputação dos provedores. A pergunta de negócio é a mesma de sempre: a campanha chega na caixa de entrada e gera resposta? Se você já mede os resultados de marketing, veja também [Tráfego de IA no GA4: como medir ChatGPT e Gemini](/artigos/trafego-de-ia-no-ga4-como-medir/) para uma visão mais completa do que chega ao site.

## Perguntas rápidas

:::faq
Q: Preciso de DMARC se envio poucos e-mails?
A: Os requisitos de volume miram remetentes em massa, mas o Yahoo aplica parte das regras a todos, e autenticar é uma boa prática em qualquer volume.

Q: p=none é suficiente?
A: Para cumprir o mínimo citado por Yahoo e Microsoft, sim. Mas p=none só monitora e não impede que terceiros falsifiquem o seu domínio. Avance a política depois de revisar os relatórios.

Q: SPF e DKIM passando bastam para o DMARC passar?
A: Não necessariamente. O DMARC exige alinhamento do domínio do From com o do SPF ou do DKIM.

Q: Cancelamento com um clique é obrigatório?
A: O Yahoo exige o cabeçalho com suporte a um clique para mensagens de marketing. A Microsoft trata o descadastro funcional como recomendação. Em qualquer caso, é o que o usuário espera.

Q: Por que meu e-mail foi rejeitado no Outlook?
A: O erro 550 5.7.515 indica que o domínio de envio não atende ao nível de autenticação exigido. Revise SPF, DKIM e DMARC.
:::

## Fontes

- [Yahoo: Sender best practices](https://senders.yahooinc.com/best-practices/) (fonte primária)
- [Microsoft: Outlook's new requirements for high-volume senders](https://techcommunity.microsoft.com/blog/microsoftdefenderforoffice365blog/strengthening-email-ecosystem-outlooks-new-requirements-for-high%E2%80%90volume-senders/4399730) (fonte primária)
- [dmarc.com: Gmail and Yahoo's sender requirements, explained](https://dmarc.com/en/blog/gmail-yahoo-sender-requirements) (a empresa vende ferramenta de DMARC)
- [DMARCguard: Google, Yahoo & Microsoft DMARC Requirements](https://dmarcguard.io/blog/google-yahoo-dmarc-requirements/) (a empresa vende ferramenta de DMARC)
- [MarkRelay: Bulk Sender Requirements](https://markrelay.com/research/bulk-sender-requirements-gmail-yahoo-outlook) (a empresa vende produto de e-mail)

As informações sobre o Gmail vêm de fontes secundárias. Confirme na documentação oficial do Google antes de decidir.

Quer organizar o e-mail e a martech da sua operação? [Fale comigo](#contato).
