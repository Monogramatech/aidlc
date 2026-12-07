# Aula 3.1, Parte 2: Viabilidade, rascunhos de tela e a passagem para a Inception

**No vídeo:** Viabilidade, time, telas e a passagem para a Inception

Vídeo da playlist "Curso de AI-DLC: desenvolvimento com agentes de IA, da ideia ao deploy", no canal MonogramaTech no YouTube.

## O que esta parte mostra

Antes de a Inception começar, uma checagem conferiu se a intenção, o recorte do escopo, a lista priorizada e as telas batiam. Esta parte mostra as cinco etapas que levaram até ali, na execução real do curso.

Nesta parte você vê:
- a pesquisa de mercado: por que construir, o que é básico e o que ficou como hipótese;
- a viabilidade: as tecnologias, o prazo, onde o app roda, o login e os riscos;
- a formação do time (com um time de exemplo) e o conflito que o agente perguntou como tratar;
- os rascunhos de tela e os achados do revisor;
- a aprovação com a passagem, retomada no dia seguinte, e a checagem entre as fases, com o limite dela.

11.4 (commit 61fdb12) no Claude Code, com o Sonnet 5.5, as sessões 1 e 2 da execução da Aula 0.2 (18 e 19/11/2026); o repositório suporta outros harnesses, e o curso usa um, sem ranking. O app de chamados e o time são exemplos.

## Reproduza

Esta parte não tem bloco próprio: ela lê as sessões 1 e 2 da execução da Aula 0.2. Numa execução sua, cada etapa grava as perguntas e os documentos em aidlc/spaces/default/intents/(pasta do trabalho)/ideation/(etapa)/, e a checagem da passagem em verification/. A instalação e a configuração do AI-DLC 2.11.4 estão testadas na descrição da Aula 0.1. Rodar o agente consome o seu plano ou a sua API.

## Exercício

Pense num projeto seu. Que etapa da Ideation ele pularia, e por quê?

<details><summary>Uma boa resposta</summary>

Depende do projeto. Nesta execução, o agente perguntou se era uma pessoa só; nesse caso, ele pularia a formação do time. Sem tela, os rascunhos saem; numa mudança simples e sem risco técnico, a viabilidade também. O mvp já tira a pesquisa de mercado, a formação do time e a aprovação.

</details>

## Fontes

- awslabs/aidlc-workflows v2.11.4 (commit 61fdb12, 13/11/2026): docs/guide/04-phases-and-stages.md, docs/guide/05-scopes-and-depth.md e os arquivos das etapas em core/aidlc-common/stages/ideation/
- laboratório: Claude Code 2.1.327 e 2.1.328 com o Sonnet 5.5, sessões 1 e 2 de 18 e 19/11/2026 (consultados em 22/11/2026)
