---
title: "O que é ICM no poker: por que a ficha do torneio não é uma fatia fixa do prêmio"
seoTitle: "O que é ICM no poker, com exemplo em números"
description: O que é o ICM no poker de torneio, de onde vem o modelo de Malmuth-Harville e um exemplo com três jogadores em que a conta fecha em R$ 1.000.
date: 2026-12-02
updated: 2026-12-02
cover: /img/blog/o-que-e-icm-no-poker/cover.jpg
coverAlt: "Capa do guia O que é ICM no poker: a ficha do torneio e a fatia do prêmio"
capaTema: cartas
capaChamada: "Guia · Matemática"
capaTitulo: "O que é ICM"
capaSubtitulo: "No torneio, ficha não é prêmio."
capaSelo: "Maiores de 18"
tags: [matemática, torneio, guia, jogo responsável]
resumo: ICM (Independent Chip Model) é um modelo que estima a fatia do prêmio de cada jogador a partir das fichas e da tabela de pagamentos. A chance de terminar em primeiro é proporcional às fichas. Com três jogadores, pilhas de 5.000, 3.000 e 2.000 e prêmios de R$ 500, R$ 300 e R$ 200, as fatias saem em R$ 383,93, R$ 327,50 e R$ 288,57. Quem tem metade das fichas não tem metade do prêmio. O modelo supõe habilidade igual e não lê blinds futuros. Não garante resultado.
passosTitulo: Como ler uma conta de ICM em quatro passos
passos:
  - Separe as fichas de cada jogador e a tabela de prêmios. Sem os dois, a conta não existe.
  - A chance de cada um terminar em primeiro é a parte dele nas fichas que ainda estão em jogo.
  - As posições seguintes usam a mesma regra, tirando quem já foi colocado na frente.
  - Multiplique cada chance pelo prêmio daquela posição e some. O total é a fatia estimada, não um pagamento garantido.
faq:
  - q: O que é ICM no poker?
    a: É um modelo matemático que transforma a pilha de fichas de um torneio em fatia estimada do prêmio, usando a tabela de pagamentos. O nome em inglês é Independent Chip Model. Também é chamado de modelo de Malmuth-Harville.
  - q: No cash game a mesma conta vale?
    a: Não. No cash game a ficha tem o valor de face e o jogador pode levantar e sair com ela. No torneio a ficha só vira prêmio conforme a posição final. Por isso a conta do ICM é de torneio.
  - q: Quem criou o ICM?
    a: A lógica é de David Harville, em um artigo de 1973 sobre corridas de cavalos. Mason Malmuth aplicou a mesma conta ao poker no livro Gambling Theory and Other Topics, de 1987. O apelido Independent Chip Model veio depois.
  - q: Ter 50% das fichas significa 50% do prêmio?
    a: Não neste modelo. No exemplo do guia, 5.000 de 10.000 fichas (50%) viram cerca de 38,4% do prêmio, porque ninguém leva mais do que o primeiro lugar e os outros ainda têm chance de prêmio.
  - q: O ICM garante um acordo justo ou um resultado?
    a: Não. É uma estimativa sob hipóteses fortes, a principal delas a de que todos jogam igual. Blinds que sobem, diferença de habilidade e o tempo que falta mudam a situação. A fatia calculada não é dinheiro já ganho.
---

No cash game, a ficha que você tem na frente vale o que está escrito nela: se levantar e sair, leva esse valor. No torneio isso não acontece. A ficha só se converte em prêmio quando alguém termina o evento, e a tabela paga posições, não fichas. O **ICM** é o modelo que tenta estimar essa conversão antes do fim.

## O que a sigla quer dizer

ICM vem de *Independent Chip Model*, modelo da ficha independente. A ideia central é simples de enunciar e chata de calcular à mão quando há muita gente:

1. A chance de um jogador terminar em **primeiro** é a parte dele nas fichas que ainda estão em jogo.
2. Se outro jogador fica em primeiro, a chance de cada um ficar em **segundo** usa a mesma regra, agora sem as fichas de quem já foi colocado na frente.
3. A fatia do prêmio é a soma de cada chance multiplicada pelo valor daquela posição.

O modelo trata os jogadores como **iguais em habilidade**. Ele não olha posição na mesa, cartas, nem quem tende a quebrar quem. Olha pilha e tabela. Por isso serve como conta de referência, não como retrato de uma mão real.

A lógica é anterior ao nome. O estatístico David Harville descreveu o método em 1973, para estimar segundos e terceiros lugares em corrida de cavalos. Mason Malmuth aplicou a mesma conta ao poker de torneio no livro *Gambling Theory and Other Topics*, de 1987. O apelido ICM ficou conhecido mais tarde. Em textos de torneio o modelo também aparece como **Malmuth-Harville**.

Com dois jogadores, essa conta coincide com a chance proporcional às fichas. Com três ou mais, as probabilidades de cada posição são uma aproximação. O que se usa na prática é a **fatia esperada do prêmio**, e mesmo essa fatia é estimativa.

## Por que metade das fichas não é metade do prêmio

Imagine três jogadores e 10.000 fichas no total. A tabela paga R$ 1.000 assim: R$ 500 para o primeiro, R$ 300 para o segundo e R$ 200 para o terceiro. É um exemplo de estudo, não um torneio real.

| Jogador | Fichas | Parte das fichas | Fatia ICM do prêmio |
|---|---:|---:|---:|
| A | 5.000 | 50% | R$ 383,93 (38,4%) |
| B | 3.000 | 30% | R$ 327,50 (32,8%) |
| C | 2.000 | 20% | R$ 288,57 (28,9%) |

A soma fecha em R$ 1.000. Quem tem metade das fichas não aparece com metade do prêmio: o primeiro lugar paga R$ 500, não R$ 1.000, e os outros dois ainda recebem alguma coisa mesmo se terminarem atrás. A pilha curta, no outro extremo, vale **mais por ficha** do que a pilha grande, porque R$ 200 do terceiro lugar já estão relativamente perto.

Essa é a diferença para o [cash e para a equity de uma mão](/blog/equity-no-poker). Equity de mão estima a fatia de um pote se as cartas forem até o fim. ICM estima a fatia de uma **tabela de prêmios** a partir das pilhas. São contas vizinhas, com perguntas diferentes.

## O que a conta muda num confronto de pilha curta

Use o mesmo exemplo. C, com 2.000, coloca tudo em jogo contra A, e A paga. Só há dois desfechos: C dobra para 4.000 e A fica com 3.000, ou C sai em terceiro e leva os R$ 200. B continua com 3.000 nos dois casos.

| Desfecho | Fatia de C | Diferença contra os R$ 288,57 de antes |
|---|---:|---:|
| C perde e sai em 3º | R$ 200,00 | perde R$ 88,57 |
| C dobra para 4.000 | R$ 354,29 | ganha R$ 65,71 |

O ganho de dobrar é menor do que a perda de sair. Se esse confronto fosse uma moeda, 50% para cada lado, a fatia esperada de C cairia para cerca de R$ 277,14, uns **R$ 11,43 abaixo** do que ele tinha antes de arriscar. A média não diz o que acontece nesta mão. Diz que, neste exemplo e neste modelo, trocar a pilha num 50% reduz a fatia do prêmio.

É daí que vem a frase "a ficha que se perde pesa mais do que a ficha que se ganha". Ela descreve essa assimetria da tabela. Não é uma ordem para desistir, nem uma promessa de que desistir melhora o seu dinheiro no longo prazo. [Variância](/blog/variancia-no-poker) continua valendo: uma decisão pode estar alinhada com a conta e ainda assim você termina atrás naquela tarde.

O tamanho da pilha em [big blinds](/blog/stack-em-big-blinds) muda o quadro de outro jeito. O ICM, na forma clássica, **não coloca os blinds futuros na conta**. Quando o blind sobe rápido em relação à pilha, a pressão de tempo existe e o modelo não a vê.

## Onde a conta é mais usada

Três usos aparecem em qualquer livro de torneio:

- **Acordo de mesa final.** Em vez de dividir o que falta na proporção das fichas (o chamado chip chop), o grupo pode dividir pela fatia do modelo. Continua sendo acordo entre as pessoas, não um resultado obrigatório.
- **Perto da zona paga.** Quando sair do torneio custa o prêmio inteiro e acumular fichas não aumenta o primeiro lugar na mesma proporção, a diferença entre ficha e prêmio fica grande.
- **Leitura da tabela.** Antes de memorizar jogada, vale ler quanto cada posição paga. Uma tabela muito plana e uma tabela muito íngreme não produzem a mesma conta, ainda com as mesmas pilhas.

Nada disso escolhe a sua mão por você. A conta só traduz pilha em prêmio sob uma hipótese que quase nunca é verdade na mesa: a de que todos jogam igual.

:::nota
Resposta curta: ICM estima quanto do prêmio cabe a cada pilha, não quanto a ficha vale no caixa. No exemplo, 50% das fichas viram R$ 383,93 de um prêmio de R$ 1.000. Dobrar ou quebrar num 50% não é simétrico: neste caso, a perda de fatia é maior do que o ganho.
:::

## Limites do modelo

- **Habilidade igual.** Se alguém joga melhor, a chance real de terminar na frente não é só a parte das fichas.
- **Três jogadores ou mais.** A probabilidade de cada posição é aproximada. Use a fatia do prêmio, e ainda assim como estimativa.
- **Sem blinds futuros.** A forma clássica não vê o relógio do torneio.
- **Não é dinheiro em caixa.** A fatia calculada não pode ser sacada. Só a tabela, no fim, paga alguém.
- **Não cabe no cash.** Lá a ficha já tem valor de face. Misturar as duas contas é o erro mais comum de quem vem do [jogo a dinheiro](/blog/gestao-de-banca-no-poker).

Formatos diferentes, como freezeout, rebuy ou satélite, mudam a tabela e portanto mudam a conta. O guia de [formatos de torneio](/blog/formatos-de-torneio-poker-online) descreve essas estruturas, sem substituir a leitura do regulamento do evento em que você está.

## Jogue com consciência

ICM é ferramenta de leitura, não atalho. Nenhum modelo zera o risco de perder o buy-in de um torneio. Antes de sentar, defina quanto pode perder e por quanto tempo vai jogar, e pare ao atingir qualquer um dos dois.

O conteúdo é educativo e para **maiores de 18 anos**. Não há promessa de ganho: o poker envolve risco de perda. Se o jogo deixou de ser lazer, procure ajuda: CVV (telefone 188) e Jogadores Anônimos Brasil.
