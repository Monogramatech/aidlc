# Aula 4.1, Parte 2: Histórias de usuário, personas e critérios de aceite

**No vídeo:** Histórias de usuário, critérios de aceite e quem decide

Vídeo da playlist "Curso de AI-DLC: desenvolvimento com agentes de IA, da ideia ao deploy", no canal MonogramaTech no YouTube.

## O que esta parte mostra

No meio das perguntas das histórias, a pessoa colou uma tabela de urgência inteira. O agente não reescreveu nada com ela: perguntou antes se a tabela substituía o que já estava aprovado. Esta parte abre a etapa das histórias de usuário, na execução real do curso.

Nesta parte você vê:
- quando a etapa das histórias roda, e a rodada em grupo de três agentes, prevista na etapa e desligada no escopo feature;
- as nove perguntas, três delas ligadas aos riscos aceitos na análise de requisitos;
- a tabela colada e as duas perguntas que o agente fez sobre ela;
- as personas, as 21 histórias e os 46 critérios de aceite numerados, e um critério que chegou até o código;
- a revisão, com cinco achados, e a aprovação.

11.4 (commit 61fdb12) no Claude Code, com o Sonnet 5.5, a sessão 2 da execução da Aula 0.2 (19/11/2026); o repositório suporta outros harnesses, e o curso usa um, sem ranking. O app de chamados é um exemplo.

## Reproduza

Esta parte não tem bloco próprio: ela lê a sessão 2 da execução da Aula 0.2. Numa execução sua, a etapa das histórias grava as perguntas, as personas, as histórias e a avaliação em aidlc/spaces/default/intents/(pasta do trabalho)/inception/user-stories/, e a revisão em reviews/. A instalação e a configuração do AI-DLC 2.11.4 estão testadas na descrição da Aula 0.1. Rodar o agente consome o seu plano ou a sua API.

## Exercício

A pessoa colou uma tabela que mudava regras já aprovadas. Por que o agente perguntou, em vez de reescrever as histórias com ela?

<details><summary>Uma boa resposta</summary>

A tabela contradizia o que a própria pessoa tinha respondido e aprovado. As regras mandam perguntar nesse caso, e decidir o que construir é da pessoa. Por isso, ele deu três saídas: substituir, aproveitar uma parte ou manter o aprovado. Ela manteve, e essa tabela ficou para uma versão futura.

</details>

## Fontes

- awslabs/aidlc-workflows v2.11.4 (commit 61fdb12, 13/11/2026): core/aidlc-common/stages/inception/user-stories.md, core/scopes/aidlc-feature.md e aidlc-enterprise.md, core/aidlc-common/stages/construction/build-and-test.md e AGENTS.md
- laboratório: Claude Code 2.1.328 com o Sonnet 5.5, sessão 2 de 19/11/2026 (consultados em 22/11/2026)
