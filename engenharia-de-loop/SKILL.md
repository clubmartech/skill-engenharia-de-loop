---
name: engenharia-de-loop
description: >-
  Desenha, registra, roda e audita loops de agente — trabalho que se repete sem alguém pedir
  (/loop, agendamento, hook, lote): portão, estado lido antes de agir, plano com critério de
  pronto, verificador separado (maker/checker), diário com raciocínio registrado, disjuntor e
  subida de estágio por evidência. Use para "cria um loop", "isso pode rodar sozinho?", "agenda
  isso", "o loop travou", "por que ele fez isso", "feedback loop", "harness", "verificador". NÃO
  use para o loop do negócio (`negocio-loop`), integração entre ferramentas
  (`automacoes-integracoes`) nem rotina de reunião (`operacoes-marketing`).
license: MIT
metadata:
  author: "Dionatha Rodrigues - Club Martech"
---

<!-- INTERFACE:BEGIN -->
## Interface de entrada e passagem

Consulte [o contrato desta skill](references/interface.md) quando precisar escolher contexto, formato ou encaminhar o resultado. Ele define entrada, saída, limites e relações; o método específico continua abaixo.
<!-- INTERFACE:END -->

## Antes de começar: contexto do projeto

Esta skill se adapta ao seu projeto pelo arquivo de contexto (`CONTEXTO-DO-PROJETO.md` na raiz do projeto,
ou o caminho em `CONTEXTO_PROJETO`). Campos que ela usa: `operacao.loops_registro`, `operacao.loops_script`,
`operacao.loops_regra`, `operacao.agente_verificador`, `operacao.aprovacao`, `operacao.regras_do_projeto`.
Os nomes são sugestões (registro `LOOPS/REGISTRO.json`, script `loops.py`, estado `LOOPS/<id>/ESTADO.md`).
Se o arquivo não existir ou faltar um campo necessário, pergunte ao usuário só o que faltar para a tarefa
atual e ofereça gravar no arquivo (modelo em `references/contexto-do-projeto.md`). Nunca invente valores.

# Engenharia de loop — parar de reescrever o pedido e desenhar o ciclo

Um agente rodado uma vez depende de quem escreve o pedido. Um loop depende do **desenho**: o que
ele lê antes de agir, como sabe que acabou, quem confere, onde anota e quando para. Quase todo loop
que dá errado errou em uma dessas cinco perguntas — não no modelo.

## As seis peças

| Peça | Pergunta | Sem ela |
| --- | --- | --- |
| **Gatilho** | o que faz a rodada começar? | é execução avulsa, não loop |
| **Skill** | onde está o jeito certo de fazer? | cada rodada redescobre e chuta |
| **Conector** | o que ele lê e escreve fora do disco? | só sugere, não opera — ou opera demais |
| **Executor ≠ verificador** | quem faz e quem confere? | aprova o próprio erro |
| **Estado** | onde parou, o que espera humano? | amnésia; refaz o que já escalou |
| **Diário** | o que fez em cada rodada e por quê? | ninguém explica a terça-feira |

Comece com **gatilho + uma skill + estado**. Acrescente verificador quando o loop passar a produzir
algo; conector com escrita só depois que o diário mostrar rodadas limpas.

## O ciclo de cada rodada

1. **Portão** — pausa geral, loop pausado ou circuito aberto → pare, sem contornar.
2. **Estado** — leia antes de olhar o mundo.
3. **Triagem** — só sinal; ruído anotado com o porquê. Nada acionável → registre "vazio" e saia.
4. **Plano + critério de pronto + limite** — uma linha cada. Critério que não se verifica não é
   critério. O limite diz o que a rodada **não** pode fazer para cumprir o critério (apagar ou
   afrouxar a checagem, pular o item difícil, baixar a meta); critério sem limite convida a trapaça.
   Havendo número de fora (contagem no CMS, total do analytics, painel da plataforma), o critério
   confere contra ele antes da checagem própria.
5. **Ação mínima** — dentro do estágio; lote em dry-run → 1 → poucos → todos.
6. **Verificação por outro** — recebe critério e resultado, nunca o raciocínio de quem fez; postura
   padrão: reprovar; sem como checar → escala.
7. **Registro** — resultado, plano, critério, evidência, veredito; pode o estado.
8. **Escalada** — o que pede decisão vira item "aguardando humano". Avise só quando houver decisão.

**Raciocínio registrado, não pensamento despejado.** O que se guarda é a cadeia de decisão em campos
curtos (plano → critério → evidência → veredito): é auditável, comparável entre rodadas e permite
discordar depois. O pensamento interno do modelo não é nada disso.

## Quatro portões e o teto de revisão

| Portão | Pergunta | No ciclo |
| --- | --- | --- |
| **Pré-voo** | a rodada pode começar? | passo 1 |
| **Revisão** | a saída desta rodada está pronta? | passo 6 |
| **Escalação** | quem decide isto? | passo 8 |
| **Abortar** | é preciso parar e guardar o que existe? | disjuntor aberto, pausa do loop ou chave geral: encerra a rodada preservando estado e diário |

**Revisão tem teto: 3 iterações por item.** Se a rodada N repete o achado da N-1, ou a correção não
alterou o resultado, pare e **escale** em vez de iterar de novo. É o disjuntor aplicado dentro da
rodada (repetição = parar e escalar), não uma segunda regra; o item parado só volta com decisão escrita.

## Desenhar um loop novo — a ficha

**Antes da ficha: vale um loop?** Só se as quatro valerem: a tarefa se repete pelo menos toda
semana; a verificação pode ser automática; o orçamento aguenta as rodadas; o agente tem como
executar e ver o resultado. Faltou uma → faça à mão ou de outro jeito, e diga por quê.

Preencha antes de rodar a primeira vez. Campo vazio é a falha que vai acontecer.

| Campo | Pergunta |
| --- | --- |
| objetivo | uma frase: o que ele entrega |
| não faz | o que parece do escopo e não é |
| age | `relata` · `propoe` · `prepara` · `altera` |
| estágio | 1 rascunho · 2 assistido · 3 supervisionado · 4 autônomo |
| toca externo / reversível | publica, envia, gasta, mexe em produção? dá para desfazer? |
| gatilho e cadência | relógio, evento ou pedido; intervalo em **horas, não minutos** |
| executor / verificador | dois nomes diferentes |
| orçamento | itens, tentativas, chamadas pagas por rodada |
| parada | condição objetiva de fim de rodada |
| limite do critério | o que não pode fazer para chegar ao pronto |
| conferência de fora | o número externo que confirma o resultado, se existir |
| escala para | quem decide e por onde fica sabendo |

| `age` | Estágio máximo |
| --- | --- |
| relata, propoe | 4 |
| prepara | 4 se interno; **3** se toca o externo |
| altera | 4 só se reversível e interno |

Por **relógio** (cron, agendamento, `/loop`) só relata, propõe ou prepara — alterar exige a regra do
próprio loop autorizando por escrito. Por **evento** (hook) pode alterar derivado reversível.

## Quando o loop dá errado

| Sintoma | Causa provável | Conserto |
| --- | --- | --- |
| tenta o mesmo item sem convergir | sem disjuntor, revisão sem teto, ou causa mal diagnosticada | disjuntor (3 falhas / mesmo erro 2×) entre rodadas; teto de 3 revisões por item dentro da rodada → escalar; rearmar só com decisão escrita |
| aprova e quebra depois | verificador de fachada | verificador separado que **roda** a checagem |
| refaz o que já escalou | não lê o estado | passo 2 antes de qualquer coisa |
| estado cita o que já resolveu | sem poda | podar no registro |
| ninguém lê os avisos | avisa a cada rodada | avisar só com decisão a tomar |
| "aproveitou e arrumou" | plano frouxo | plano de uma linha; verificador confere escopo |
| passa no critério e o resultado está errado | critério sem limite (a rodada afrouxou a checagem) ou só auto-asserção | limite escrito ao lado do critério; conferir contra número de fora |
| registrado e nunca roda | agendamento por máquina parou | alerta de atraso pelo diário, não pelo arquivo |

**Nunca aumente o limite para continuar rodando.** Escalar é o mecanismo funcionando.

## Subir de estágio

Por evidência do diário, não por impressão: uma semana de rodadas sem reprovação para ir de 2 a 3;
várias semanas no 3 antes do 4, quando o 4 é permitido. Ao subir, revise o verificador — o que
bastava com humano olhando pode não bastar sem.

## Ferramentas e caminhos do projeto

Registro de loops, estado, diário, script de portão e o agente verificador — como montar o mínimo de cada um
e os campos de contexto: [`references/contexto-do-projeto.md`](references/contexto-do-projeto.md). O princípio
é o mesmo de qualquer projeto: o **portão, o registro e o disjuntor ficam num script** (não na memória do
agente), o **estado e o diário ficam em arquivo** (não na conversa) e o **verificador é outro agente**.

## Conecta com

| Quando o trabalho for… | Vá para |
| --- | --- |
| o loop de aprendizado do negócio | `negocio-loop` |
| integração entre ferramentas, webhook, iPaaS | `automacoes-integracoes` |
| desenhar o processo antes de automatizar | `operacoes-marketing` |
| exigir evidência para um veredito | `exigencia-de-evidencia` |
| atacar a causa do que reincide | `pensamento-critico` |
| criar a skill ou o agente que o loop usa | `skills-e-agentes` |
| rotina humana de acompanhamento | `operacoes-marketing` |

Skill da suíte não instalada? Siga o método desta e avise o usuário de qual apoio ficou de fora.
