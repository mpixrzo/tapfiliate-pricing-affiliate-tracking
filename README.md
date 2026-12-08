# Software de rastreamento de afiliados: quanto custa o Tapfiliate, o que cada plano cobre e como o clique vira conversão (com tabela de planos e custo real no ano)

O Tapfiliate começa em **US$ 89 por mês**, com 5.000 cliques e 500 conversões incluídos, um programa ativo, 50 afiliados e um único usuário de equipe. Essa faixa resolve o caso de quem está lançando o primeiro programa de afiliados em site próprio, loja Shopify, WooCommerce ou produto SaaS com cobrança no Stripe. Para a maioria de quem chega até aqui, é o plano certo, e não o de cima.

O que este texto entrega: o custo mensal real depois que os limites estouram, o caminho técnico que faz um clique virar comissão aprovada (e os dois pontos onde ele costuma quebrar) e em que situação um tracker brasileiro encaixa melhor que o Tapfiliate.

> **Escolha rápida:** primeiro programa, até 50 afiliados e 5.000 cliques por mês → plano inicial de **US$ 89/mês**. O excedente custa US$ 1,50 por mil cliques e US$ 15 por mil conversões; quando essa soma passar de US$ 110/mês, vale comparar com o Scale.
> 👉 [ver os planos e preços atuais do Tapfiliate](https://tapfiliate.com/pricing?ref=yjrkyjf)

## Os planos do Tapfiliate, com preço e limite de cada um

A estrutura é de três faixas. O plano inicial concentra os limites que decidem a vida de quem está começando; o Scale atende operação em crescimento; o Enterprise é contrato sob medida.

| Plano | O que vem incluído | Preço | Cobrança | Contratar |
| --- | --- | --- | --- | --- |
| Inicial | 1 programa ativo, 50 afiliados, 5.000 cliques/mês, 500 conversões/mês, 1 usuário de equipe, 30+ integrações | **US$ 89/mês** | Mensal | [ver o plano inicial](https://tapfiliate.com/pricing?ref=yjrkyjf) |
| Scale | Faixa intermediária, para operação em crescimento | **US$ 199/mês** ou **US$ 166/mês** no plano anual | Mensal ou anual | [ver o Scale no mensal e no anual](https://tapfiliate.com/pricing?ref=yjrkyjf) |
| Enterprise | Recursos sem teto, condições definidas caso a caso | Sob consulta | Sob consulta | [consultar o Enterprise](https://tapfiliate.com/pricing?ref=yjrkyjf) |

Os limites fechados de cliques e conversões do Scale e do Enterprise não aparecem na página de preços; peça a confirmação por chat antes de subir de faixa por causa de volume. Os números do plano inicial, esses, estão públicos e são os que importam para a conta deste artigo.

### O que pesa na fatura e quase ninguém compara

| Item | Número no plano inicial | Efeito prático |
| --- | --- | --- |
| Cliques | 5.000/mês | Excedente de **US$ 1,50 por 1.000 cliques** |
| Conversões | 500/mês | Excedente de **US$ 15 por 1.000 conversões** |
| Afiliados | 50 | Cadastro novo acima disso exige faixa superior |
| Programas ativos | 1 | Programas arquivados não contam para o limite |
| Usuários de equipe | 1 | Segunda pessoa no painel exige faixa superior |

Repare na assimetria: conversão excedente custa dez vezes mais que clique excedente. Um programa com muito tráfego e pouca venda quase não sente o teto; um programa de conversão alta com tráfego enxuto sente rápido.

## Como o Tapfiliate sabe que a venda veio do seu afiliado

Existem dois caminhos de entrada. No navegador, o script da própria plataforma registra o clique e guarda o identificador. No servidor, você envia um postback por GET ou POST com a API key no cabeçalho `X-Api-Key` — o caminho para quem vende dentro de app, em backend ou em plataforma onde não dá para rodar JavaScript na página de obrigado.

Na hora de atribuir, você manda um identificador: o do clique, o código de indicação ou o ID do cliente. Se mandar mais de um no mesmo pedido, o primeiro da lista vence. Escolha um e padronize, porque misturar dois identificadores diferentes no mesmo envio é como atribuir comissão ao afiliado errado.

Toda conversão tem um `external_id`, e é por ele que a plataforma atualiza o registro: aprovar, reprovar, corrigir valor. Cada atualização recalcula as comissões, e a chave de API usada precisa da permissão de aprovar comissões, senão a resposta é 403. A atualização também substitui os metadados enviados: até 40 chaves, 64 caracteres na chave e 255 no valor. Deixar o campo de metadados de fora apaga o que estava guardado.

Do lado do afiliado, o postback é montado no portal dele (o dono do programa também pode criar em nome dele). Você escolhe título, programas e fontes (campo vazio significa todos), evento (Conversion ou Customer), status (Create, Update ou os dois), método HTTP, a URL HTTPS de destino e o mapa de parâmetros com as macros.

### As duas falhas que fazem o painel mentir

A primeira é do afiliado. A macro `${commission_amount}` só carrega comissão aprovada. Um postback configurado apenas com status Create chega com 0,00; o valor real vem num disparo Update, disparado quando a comissão é aprovada. Quem assina só o Create recebe uma pilha de conversões zeradas e conclui que o rastreamento quebrou.

A segunda é do anunciante. Usar a API REST para criar a conversão e não repassar o sub-id do afiliado. Sem esse dado, `${click_subid}` sai vazio no postback e o afiliado nunca vê o clique dele voltar.

### O padrão de exigência subiu

Vale comparar com o que os trackers brasileiros já entregam, porque isso muda a expectativa. O Affilitrack gera um `click_id` de 22 caracteres por visita, redireciona em 302 sem página intermediária e usa chave de idempotência (workspace, merchant, clique, evento, transação) para que postback repetido devolva a mesma conversão com HTTP 200. Ele também responde 200 quando dá exceção interna, para a rede não entrar em loop de retry, e guarda conversão órfã para reconciliação posterior. Nada disso aparece na lista de recursos, mas é o que decide se o número do seu painel bate com o do anunciante.

## Quanto você paga de verdade no primeiro ano

US$ 89 por mês dão **US$ 1.068 no ano**, se você couber nos 5.000 cliques e 500 conversões.

Um programa com 20.000 cliques e 2.000 conversões mensais estoura os dois eixos. São 15 mil cliques extras, US$ 22,50, mais 1.500 conversões extras, outros US$ 22,50. A fatura vai a **US$ 134/mês**, ou **US$ 1.608 no primeiro ano**. Ainda é menos que o Scale mensal.

O Scale mensal custa US$ 2.388 no ano; no anual, US$ 166 por mês dão US$ 1.992, uma economia de US$ 396. A diferença entre o inicial e o Scale é de US$ 110 por mês. Em volume puro, o excedente do inicial precisaria passar de cerca de 73 mil cliques extras por mês (ou 7.300 conversões extras) para o salto se pagar sozinho, e o teto maior do Scale reduz esses números. Na prática, quem sobe para o Scale raramente sobe por consumo: sobe por limite de programa, de equipe ou de afiliados.

👉 [abrir o plano inicial com os limites atualizados](https://tapfiliate.com/pricing?ref=yjrkyjf)

Para comparar com outros dois nomes que aparecem na mesma pesquisa: o Post Affiliate Pro cobra **US$ 89/mês** no mensal e anuncia 10.000 solicitações de rastreamento por mês, afiliados ilimitados, 125+ plugins e 200+ plataformas. O Affilitrack começa em **R$ 97/mês** no Starter, com 20% de desconto no anual, Pix ou cartão e nota fiscal em todos os planos. São moedas diferentes, então não existe colocar os três na mesma régua sem converter; o que dá para comparar é o que cada um inclui pelo preço.

## Qual faixa faz sentido para o seu caso

**Um programa, uma pessoa na operação.** Plano inicial, sem discussão. É o cenário mais comum e o único em que o plano de entrada é obviamente suficiente.

**Dois programas ativos ou duas pessoas no painel.** O inicial não serve, porque o limite é 1 programa e 1 usuário. O salto aqui é por regra do plano, não por volume, e acontece antes de qualquer estouro de clique.

**Sub-afiliados com repasse por merchant.** Se o seu modelo é receber a conversão e repassar automaticamente para quem trouxe o clique, com valor diferente por merchant e por evento, os trackers brasileiros documentam esse fluxo em detalhe: Affilitrack define comissão fixa ou percentual (R$ 150 por SALE, 40% do recebido), URL de postback por sub-afiliado, macros `{click_id}`, `{valor}`, `{evento}`, `{txid}`, `{sub}` e disparo assíncrono com log de status HTTP. O RastroAff faz um nível só, com reversões automáticas. No Tapfiliate, confirme no teste se o repasse atende ao seu formato antes de migrar, porque esse não é o fluxo que a documentação que verifiquei descreve em primeiro plano.

**iGaming com casas que exigem parâmetro fixo.** Betano, Superbet e similares costumam pedir o clique em nomes específicos (`subid`, `clickid`, `c`, `src`) e devolver o postback em formato próprio. O Affilitrack lista presets para Betano, Superbet, Hotmart, Kiwify, Monetizze, Braip, formato Income Access e postback genérico. Se você opera CPA de bet com várias casas, esse mapeamento pronto economiza dias de homologação.

👉 [comparar o Scale no mensal e no anual](https://tapfiliate.com/pricing?ref=yjrkyjf)

## Quando o Tapfiliate não é a melhor escolha

O que você compra aqui é um pacote de integrações, um portal de afiliado com a sua marca e em vários idiomas, comissões CPA, RevShare e recorrentes, rastreamento por cupom, recrutamento e gestão em massa de afiliados, exportação de dados e conexões com Zapier e Mailchimp. O que não está no pacote é pagar afiliado.

- **Pagamento em lote por SEPA:** o RastroAff lista lotes SEPA para saldos aprovados. Para quem paga afiliado europeu, isso resolve uma etapa que o Tapfiliate deixa para fora.
- **Painel white label com domínio próprio:** o RastroAff oferece marca, domínio próprio no painel de parceiros e nos links de tracking a partir do Growth, com HTTPS automático. No Tapfiliate, o recurso listado é branding do portal e suporte a vários idiomas; confirme o nível de personalização antes de prometer painel com o seu domínio ao parceiro.
- **Atribuição por cupom sem clique e revshare de iGaming:** o RastroAff atribui venda pelo código do cupom mesmo sem clique registrado, importa relatório de CRM da marca e calcula revshare, CPA ou híbrido com negative carryover. O Tapfiliate lista rastreamento por cupom entre os recursos do plano inicial, mas o fluxo de NGR por jogador é território dos trackers de iGaming.
- **Pix, nota fiscal e suporte em português:** o Affilitrack cobra em real, aceita Pix ou cartão, emite nota fiscal em todos os planos e oferece 7 dias de teste sem cartão. Se o teste acabar sem assinatura, o painel é bloqueado, mas os links e os postbacks continuam gravando — detalhe que evita perder conversão de campanha ativa.

## Perguntas que aparecem antes de assinar

**Tem teste grátis?**
A página de preços do Tapfiliate anuncia teste gratuito. Duração e exigência de cartão mudam, então confirme na tela de cadastro antes de contar com um prazo específico.

**Como é cobrado o excedente de cliques e conversões?**
US$ 1,50 por 1.000 cliques e US$ 15 por 1.000 conversões acima do que o plano inclui, no plano inicial. Os dois eixos são contados separadamente, e o segundo pesa dez vezes mais.

**Trocar de plataforma perde conversões já registradas?**
As conversões que já estão no painel ficam. O risco está nos links distribuídos: cada link carrega o identificador do clique na plataforma antiga, e um clique gerado lá não aparece no sistema novo. Planeje a virada com uma janela em que os dois ficam no ar, respeitando a duração de cookie configurada no Tapfiliate, que é ajustável.

**Dá para atribuir venda por cupom, sem clique registrado?**
O plano inicial lista rastreamento por cupom entre os recursos. Para o pedido que chega só com o código, sem clique prévio, vale testar a regra de atribuição antes de prometer ao influenciador que ele será pago pelo cupom.

**O dono do programa pode criar o postback do afiliado?**
Pode. O afiliado configura no portal dele, e o dono do programa também consegue criar em nome dele pelo próprio painel, escolhendo programas, fontes, evento e status.

## A decisão, por situação

Programa único, até 50 afiliados, menos de 5 mil cliques por mês e uma pessoa na operação: **plano inicial de US$ 89**, e o excedente é barato o suficiente para não justificar salto de faixa antes da hora. Precisa de um segundo programa ativo, de mais gente no painel ou de passar de 50 afiliados: suba para o Scale, e prefira o anual se você já sabe que vai ficar, porque a diferença é de US$ 396 no ano. Opera CPA de bet com várias casas, paga afiliado por SEPA ou precisa de painel com o seu domínio: o Tapfiliate não cobre isso, e os trackers brasileiros citados acima cobrem.

Antes de fechar, confirme duas coisas: o teto de cliques e conversões da faixa escolhida (o do plano inicial está na tabela; o do Scale, não) e se a cobrança anual renova automaticamente, com qual aviso e como se cancela.

👉 [escolher o plano na página oficial de preços do Tapfiliate](https://tapfiliate.com/pricing?ref=yjrkyjf)
