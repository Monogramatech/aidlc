# Aula 4.1, Parte 1: Requisitos que um agente consegue seguir

**No vídeo:** Requisitos que um agente consegue seguir: perguntas, números e o revisor

Vídeo da playlist "Curso de AI-DLC: desenvolvimento com agentes de IA, da ideia ao deploy", no canal MonogramaTech no YouTube.

## O que esta parte mostra

O revisor do AI-DLC leu os requisitos do app de chamados e apontou o buraco do centro do produto: não dava para testar quando um chamado é crítico. Esta parte abre a análise de requisitos, a primeira etapa da Inception que escreve requisitos, na execução real do curso.

Nesta parte você vê:
- o que a etapa lê antes de perguntar: a intenção, o escopo, as práticas do time e uma lista de casos de canto;
- as oito perguntas, com rótulo, contexto e opções, e a confirmação antes de escrever;
- o arquivo de requisitos como estava no gate: sete partes, um número fixo por requisito, a fonte de cada linha e critérios no formato dado, quando, então;
- a revisão do líder de produto, com seis achados, e o que aprovar faz com eles;
- as sete edições de depois, cada uma com a origem anotada.

O que o agente faz com ele? Laboratório: aidlc-workflows v2.11.4 (commit 61fdb12) no Claude Code, com o Sonnet 5.5, as sessões 2 e 4 da execução da Aula 0.2 (19/11/2026); o repositório suporta outros harnesses, e o curso usa um, sem ranking. O app de chamados é um exemplo.

## Reproduza

Esta parte não tem bloco próprio: ela lê as sessões 2 e 4 da execução da Aula 0.2. Numa execução sua, a análise de requisitos grava as perguntas, o requirements.md e a lista dos números (traceability.json) em aidlc/spaces/default/intents/(pasta do trabalho)/inception/requirements-analysis/, e a revisão em reviews/. A instalação e a configuração do AI-DLC 2.11.4 estão testadas na descrição da Aula 0.1. Rodar o agente consome o seu plano ou a sua API.

## Exercício

Um requisito diz que o sistema deve ser rápido. O que o agente faz com ele, e como você o reescreveria?

<details><summary>Uma boa resposta</summary>

Rápido não se testa, e as regras da Inception dão essa palavra como exemplo de termo vago. O agente pergunta por um limite que se mede. Nesta execução, a sétima pergunta virou o primeiro requisito de qualidade: a fila carrega em até dois segundos, com até 200 chamados abertos. Com número, dá para medir. Na Construction, a meta não passou no emulador, onde o requisito mandava medir. Como na Aula 0.2, a pessoa disse que ali não vale.

</details>

## Fontes

- awslabs/aidlc-workflows v2.11.4 (commit 61fdb12, 13/11/2026): core/aidlc-common/stages/inception/requirements-analysis.md, core/knowledge/aidlc-product-agent/corner-checklist.md e docs/guide/05-scopes-and-depth.md
- laboratório: Claude Code 2.1.328 e 2.1.329 com o Sonnet 5.5, sessões 2 e 4 de 19/11/2026 (consultados em 22/11/2026)
