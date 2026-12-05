# engenharia-de-loop

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Camada de IA**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Desenha, registra, roda e audita loops de agente — trabalho que se repete sem alguém pedir (/loop, agendamento, hook, lote): portão, estado lido antes de agir, plano com critério de pronto, verificador separado (maker/checker), diário com raciocínio registrado, disjuntor e subida de estágio por evidência.

**Quando usar.** Use para "cria um loop", "isso pode rodar sozinho?", "agenda isso", "o loop travou", "por que ele fez isso", "feedback loop", "harness", "verificador".

**Quando não usar.** NÃO use para o loop do negócio (`negocio-loop`), integração entre ferramentas (`automacoes-integracoes`) nem rotina de reunião (`operacoes-marketing`).

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Descreva o trabalho que se repete e com que frequência ele deveria rodar sozinho.
2. Peça a ficha do loop: objetivo, o que ele nunca faz, estágio de autonomia, verificador, orçamento e parada.
3. Registre o loop no REGISTRO.json e use o portão antes e o registro depois de cada rodada.

## Exemplo

**Pedido ao agente:**

> Quero que todo domingo uma rotina confira se os relatórios de vendas da semana da minha loja em Luanda chegaram completos e me avise só se faltar algum.

**O que você recebe:**

Ficha do loop 'conferir-relatorios-semanais': age=relata, estágio 4, gatilho de relógio semanal, executor (script de conferência), sem verificador porque só relata, orçamento de uma execução por semana, parada ao terminar, escala para notificação. Objeto JSON pronto para o registro, modelo de ESTADO.md e as três falhas que o portão evita.

## O que vem no repositório

```
SKILL.md
references/
  contexto-do-projeto.md
  interface.md
```

## Configuração

## Contexto do projeto

A skill se adapta ao seu negócio, mercado e país pelo arquivo `CONTEXTO-DO-PROJETO.md` na raiz do projeto
(ou o caminho em `CONTEXTO_PROJETO`). O modelo completo vem neste repositório
(`CONTEXTO-DO-PROJETO.modelo.md`); a skill lê só os campos abaixo. Se faltar algum, o agente pergunta só o que
a tarefa precisa e oferece gravar — nunca inventa.

| Campo | O que é / exemplo |
| --- | --- |
| `operacao.loops_regra` | ver `references/contexto-do-projeto.md` da skill |
| `operacao.loops_registro` | ver `references/contexto-do-projeto.md` da skill |
| `operacao.loops_script` | ver `references/contexto-do-projeto.md` da skill |
| `operacao.agente_verificador` | ver `references/contexto-do-projeto.md` da skill |
| `operacao.aprovacao` | quem aprova antes de publicar |
| `operacao.regras_do_projeto` | arquivo de regras/guardrails do projeto, se houver |

Detalhes, exemplos e o que acontece sem cada campo: `references/contexto-do-projeto.md` dentro da skill.

### Variáveis de ambiente

Esta skill **não lê variável de ambiente**.

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-engenharia-de-loop
cd skill-engenharia-de-loop
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Com `--projeto`, o instalador também cria no projeto o `CONTEXTO-DO-PROJETO.md` (a partir do modelo) e o
`marca.json` (a partir do exemplo), **só se ainda não existirem**. Preencha os dois com os dados do seu negócio.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `engenharia-de-loop` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`automacoes-integracoes`](https://github.com/clubmartech/skill-automacoes-integracoes)
- [`exigencia-de-evidencia`](https://github.com/clubmartech/skill-exigencia-de-evidencia)
- [`negocio-loop`](https://github.com/clubmartech/skill-negocio-loop)
- [`operacoes-marketing`](https://github.com/clubmartech/skill-operacoes-marketing)
- [`pensamento-critico`](https://github.com/clubmartech/skill-pensamento-critico)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)
- [`skills-e-agentes`](https://github.com/clubmartech/skill-skills-e-agentes)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
