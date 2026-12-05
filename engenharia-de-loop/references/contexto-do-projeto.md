# Contexto do projeto — registro, estado e portão dos loops

A `SKILL.md` traz o método (seis peças, ciclo de rodada, portões, ficha, estágios). Aqui ficam os campos de
contexto e o **mínimo de infraestrutura** para um loop ser confiável em qualquer projeto. Os nomes de arquivo
são sugestões; registre os seus nos campos. Nunca invente valores: se faltar, pergunte.

## Campos do contexto

| Campo | Para que serve | Exemplo neutro | Obrigatório? |
| --- | --- | --- | --- |
| `operacao.loops_regra` | documento de regra do projeto sobre loops (vence a skill); até onde cada estágio vai | `docs/regras-de-loop.md` | recomendado |
| `operacao.loops_registro` | registro dos loops (uma entrada por loop) | `LOOPS/REGISTRO.json` | sim para registrar |
| `operacao.loops_script` | script que faz portão, registro, disjuntor e pausa | `scripts/loops.py` | sim para rodar sozinho |
| `operacao.agente_verificador` | agente/skill que confere o resultado (≠ executor) | `verificador` | sim para estágio ≥ 2 |
| `operacao.aprovacao` | quem recebe "aguardando humano" e decide | responsável de operações | sim |
| `operacao.regras_do_projeto` | guardrails gerais | `REGRAS.md` | não |

## O mínimo de infraestrutura

| Peça | O que é | Modelo |
| --- | --- | --- |
| **Registro** | arquivo JSON com uma entrada por loop: `id`, `objetivo`, `nao_faz`, `age`, `estagio`, `toca_externo`, `reversivel`, `gatilho`, `cadencia_horas`, `executor`, `verificador`, `orcamento`, `parada`, `limite_do_criterio`, `conferencia_de_fora`, `escala_para`, `pausado` | a "ficha" da `SKILL.md`, em JSON |
| **Estado** | um `ESTADO.md` por loop, lido no passo 2 e podado no passo 7: onde parou, o que espera humano, o que já foi escalado e não se refaz | seções "Parou em", "Aguardando humano", "Já escalado", "Notas" |
| **Diário** | arquivo `execucoes.jsonl` por loop, uma linha por rodada: `quando`, `resultado` (`ok`/`vazio`/`falha`/`escalou`), `resumo`, `plano`, `criterio`, `evidencia`, `veredito`, `erro`, `acoes`, `escalacoes` | append-only; nunca editado |
| **Portão e disjuntor** | script que, no início, devolve **0 = pode rodar** ou **2 = pare** (pausa geral, loop pausado, disjuntor aberto); abre o disjuntor após 3 falhas seguidas ou o mesmo erro 2×; só se rearma com decisão humana escrita | veja os comandos abaixo |
| **Validador** | confere o registro: recusa estágio proibido para o `age`/`toca_externo` declarados, verificador igual ao executor, campo vazio, e **denuncia loop atrasado** (a cadência prevista passou sem rodada no diário) | roda no verificador de saúde do projeto |

## Os comandos que um executor chama (interface sugerida para o script)

```bash
loops.py --checar <id>        # início: 0 pode rodar, 2 pare
loops.py --registrar <id> --resultado ok|vazio|falha|escalou \
  --resumo "uma linha" --plano "..." --criterio "..." --evidencia "..." \
  --veredito aprovado|reprovado|escalado|sem-verificacao [--erro "..."] [--acoes N] [--escalacoes N]
loops.py --status
loops.py --rearmar <id> "decisão humana"
loops.py --pausar "motivo"  ·  loops.py --retomar
loops.py --validar
```

Sem `operacao.loops_script`, peça ao agente para criá-lo a partir desta interface (Python com biblioteca padrão
basta). Até existir, o loop roda no **estágio 1 (rascunho)** e o humano faz o papel de portão.

## Registrar um loop novo

1. Copie o modelo de `ESTADO.md` para `<pasta-de-loops>/<id>/ESTADO.md` (troque o marcador do id).
2. Acrescente a entrada no registro com todos os campos obrigatórios da ficha.
3. No executor (comando, script ou agente), ponha `--checar` no início e `--registrar` no fim.
4. Rode `--validar`: ele recusa estágio proibido e verificador igual ao executor.
5. Teste uma falha de propósito e confira que o disjuntor abre.

## O que é por máquina

O **agendamento** (cron, launchd, systemd timer, agendador do assistente, `/loop`) para quando a máquina desliga ou
o agendador é removido: ele é por máquina. **Estado e diário** ficam num lugar que todas as máquinas leem (o
repositório ou o drive) e valem para todas. O alerta de atraso do validador existe para denunciar exatamente o
agendamento que parou numa máquina — por isso o atraso se mede pelo diário, não pelo arquivo do agendador.

## Verificadores

Tenha um verificador genérico (recebe critério + resultado, roda a checagem, devolve `APROVA`/`REPROVA`/`ESCALA`
com evidência) e, quando o loop produz texto, um verificador editorial separado. Um verificador não corrige o que
reprovou e nunca recebe o raciocínio de quem fez.

## Outros projetos

O conjunto (regra de loops, pasta de loops, script, verificador, esta skill) deve ser empacotado num **modelo
reutilizável** (repositório-template) para as outras instâncias do mesmo dono. Correção feita aqui entra no
modelo no mesmo dia, ou as instâncias divergem.
