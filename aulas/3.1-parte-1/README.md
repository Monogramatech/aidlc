# Aula 3.1, Parte 1: Capturar a intenção e definir o escopo

**No vídeo:** Da intenção à ideia no AI-DLC: perguntas, fontes e o backlog

Vídeo da playlist "Curso de AI-DLC: desenvolvimento com agentes de IA, da ideia ao deploy", no canal MonogramaTech no YouTube.

## O que esta parte mostra

Uma frase, um app de chamados priorizados por urgência, virou em treze minutos um documento em que cada afirmação diz de onde veio. Esta parte abre a primeira etapa da Ideation e a do escopo, na execução real do curso.

Nesta parte você vê:
- quais escopos passam pela Ideation, e quais das sete etapas rodam sempre;
- as perguntas da captura da intenção: o rótulo de quem responde, o contexto, os lotes e a resposta com as suas palavras;
- o resumo para confirmar antes do documento;
- o documento de intenção com etiquetas de fonte, e as suposições que precisam da sua confirmação;
- a definição do escopo e o backlog da primeira versão, com prioridade, ordem, dependência e fonte.

11.4 (commit 61fdb12) no Claude Code, com o Sonnet 5.5, a sessão 1 da execução da Aula 0.2 (18/11/2026); o repositório suporta outros harnesses, e o curso usa um, sem ranking. O app de chamados é um exemplo.

## Reproduza

Esta parte não tem bloco próprio: ela lê a sessão 1 da execução da Aula 0.2. Numa execução sua, a captura da intenção grava as perguntas em aidlc/spaces/default/intents/(pasta do trabalho)/ideation/intent-capture/. A instalação e a configuração do AI-DLC 2.11.4 estão testadas na descrição da Aula 0.1. Rodar o agente consome o seu plano ou a sua API.

## Exercício

Na lista, o login aparece como deve ter, mas nenhuma resposta da definição do escopo pediu login. De onde ele veio, e como você confere?

<details><summary>Uma boa resposta</summary>

Pela fonte da linha. Ela aponta para a quarta pergunta da viabilidade, uma etapa que rodou antes da definição do escopo. O agente não inventou o login: trouxe uma decisão de outra etapa, e a fonte deixa você conferir. A prioridade, essa sim, é proposta dele.

</details>

## Fontes

- awslabs/aidlc-workflows v2.11.4 (commit 61fdb12, 13/11/2026): docs/guide/04-phases-and-stages.md e docs/guide/07-interaction-modes.md
- laboratório: Claude Code 2.1.327 com o Sonnet 5.5, sessão 1 de 18/11/2026 (consultados em 22/11/2026)
